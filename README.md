# Box Box — menedżer sezonu F1

Projekt z przedmiotu Bazy danych 1. Ten plik jest obowiązującą specyfikacją projektu.

Gracz zarządza jednym zespołem przez jeden sezon: kontrakty, ulepszenia i tryb jazdy przed każdym wyścigiem. Siła kierowców wynika z wyników historycznych (OpenF1). Logika gry jest w bazie danych (PL/pgSQL), a aplikacja wywołuje funkcje i prezentuje wyniki.

| | |
|---|---|
| Baza | PostgreSQL 16, schemat `box_box` |
| Aplikacja | Java 21, JavaFX, JDBC, Maven |
| Poziom docelowy | 5,0; rozszerzenie: finanse i ulepszenia (do uzgodnienia z prowadzącym) |

## Uruchomienie bazy

Wymagany Docker. Dane logowania są w pliku `.env`, który nie trafia do repozytorium.

```
cp .env.example .env      # uzupełnić POSTGRES_USER i POSTGRES_PASSWORD
docker compose up -d      # pierwszy start wykonuje skrypty z sql/
docker compose down -v    # reset bazy (usuwa wolumen z danymi)
```

Skrypty wykonują się tylko przy pustym wolumenie, więc po zmianie schematu trzeba zresetować bazę. Adres JDBC: `jdbc:postgresql://localhost:5432/box_box`. Skrypty są zwykłym SQL i działają też bez Dockera (`psql -f`).

## Rozgrywka

1. **Przed sezonem:** organizator definiuje kalendarz i siłę bolidów; menedżer kompletuje skład (`fn_sign_driver`, `fn_transfer_driver`).
2. **Przed wyścigiem:** `fn_prepare_race` tworzy zgłoszenia w `result`; menedżer ustawia tryb jazdy (`fn_set_driving_mode`) i kupuje ulepszenia (`fn_buy_upgrade`).
3. **Wyścig:** `fn_simulate_race` losuje pogodę, wyznacza pole startowe, czasy, awarie i klasyfikację; wyzwalacz księguje nagrody i pensje.
4. **Po wyścigu:** organizator nakłada kary w `penalty`; wyzwalacz przelicza `final_position`.

Kontrakty i kalendarz można zmieniać w trakcie sezonu. Rywale jeżdżą w trybie `normal` i nie kupują ulepszeń.

**Poza zakresem:** symulacja okrążenie po okrążeniu, opony i postoje, SC/VSC/czerwona flaga, kwalifikacje jako osobna sesja, wiele sezonów gry.

## Symulacja

Cały wyścig liczy jedno wywołanie `fn_simulate_race(race_id)`. Stałe do dostrojenia.

```
siła_kierowcy = siła z wyników historycznych | driver.base_strength
siła_bolidu   = team_season.base_strength + Σ poziom × strength_per_level
tempo         = siła_kierowcy + siła_bolidu + pace_bonus + losowy szum
czas_wyścigu  = lap_count × base_lap_time × pace_factor − k × tempo + strata za pole startowe
ryzyko_awarii = dnf_risk × risk_factor − Σ poziom × reliability_per_level
```

- **Pogoda:** deszcz z prawdopodobieństwem `circuit.rain_probability`; rodzaj losowany z `weather_type` o danym `is_wet`. W deszczu losowy szum jest większy.
- **Pole startowe:** siła kierowcy i bolidu plus osobne losowanie.
- **Awaria:** z prawdopodobieństwem `ryzyko_awarii` status `dnf`, losowa liczba okrążeń, `race_time = NULL`.
- **Klasyfikacja:** ukończeni według `race_time` + kary; pozostali bez `final_position`.

Tryby jazdy (`driving_mode`), wartości przykładowe: `safe` (−1,0; ×0,5), `normal` (0; ×1,0), `aggressive` (+1,5; ×2,0) jako `pace_bonus` i `risk_factor`. Bez rozszerzenia siła bolidu to tylko `base_strength`, a ryzyko zależy od pogody i trybu.

## Role

Użytkownicy to konta PostgreSQL z przypisaną rolą. Role w repozytorium są `NOLOGIN`; konta z hasłami tworzy się lokalnie.

| Rola | Uprawnienia |
|---|---|
| `organizer` | pełne prawa do tabel; przygotowanie i symulacja wyścigów, kary |
| `manager` | brak praw zapisu do tabel; zmiany wyłącznie przez funkcje dla zespołu z `team_season.is_player` |
| `viewer` | brak praw do tabel; `SELECT` tylko na widokach publicznych (`v_driver_standings`, `v_constructor_standings`, `v_race_results`, `v_driver_stats`), bez danych finansowych |

Funkcje menedżera: `fn_sign_driver` (kontrakt z wolnym kierowcą), `fn_transfer_driver` (transfer, zmienia oba kontrakty), `fn_set_driving_mode`, `fn_buy_upgrade` (rozszerzenie; kontrola budżetu i `max_level`).

## Model danych

Schemat: [sql/box_box.sql](sql/box_box.sql). Obecnie 15 tabel z PK i FK; walidacja, indeksy, widoki, funkcje, wyzwalacze i role do dodania.

| Rodzaj | Tabele |
|---|---|
| słowniki | `weather_type`, `driving_mode`, `position_reward`, `upgrade_category`* |
| główne | `team`, `driver`, `circuit`, `season`, `race` |
| asocjacyjne | `team_season` (zespół–sezon), `contract` (kierowca–zespół w sezonie), `result` (kierowca–wyścig) |
| zależne | `penalty`, `upgrade_purchase`*, `finance_transaction`* |

\* rozszerzenie; w podstawie także `position_reward.prize_money`, `team_season.starting_budget`, `contract.salary`.

**Decyzje projektowe**
- `result` = zgłoszenie + wynik: wiersz powstaje przed wyścigiem (z `driving_mode`), symulacja uzupełnia resztę.
- `penalty` → `result`: kara dotyczy wyłącznie startującego kierowcy.
- Zespół gracza: `team_season.is_player`; sezon historyczny = sezon bez zespołu gracza.
- Pogoda: jedna wartość na wyścig (`race.weather_type_id`).
- Listy wartości z parametrami są słownikami; listy samych nazw to `VARCHAR` z `CHECK`:
  - `race.status`: `planned`, `completed`, `cancelled`
  - `result.status`: `finished`, `dnf`, `dsq`, `dns`
  - `penalty.penalty_type`: `time_penalty`, `disqualification`
  - `finance_transaction.category`: `race_prize`, `salary`, `upgrade`, `transfer_fee`, `sponsor`

**Wartości wyliczane (nieprzechowywane):** punkty (`position_reward` wg `final_position`), klasyfikacje, siła kierowcy z historii, poziom ulepszenia (`COUNT` zakupów), budżet (`starting_budget + SUM(amount)`), data operacji finansowej (`race.race_date`).

### Normalizacja

Wszystkie tabele są w 3NF: wartości atomowe, sztuczne PK, brak zależności częściowych od kluczy naturalnych (np. `(race_id, driver_id)`) i przechodnich w obrębie tabeli. Świadome redundancje między tabelami, utrzymywane wyzwalaczami:

| Kolumna | Źródło | Uzasadnienie |
|---|---|---|
| `contract.car_number` | kierowca + sezon | brak osobnej tabeli; zgodność przy transferze |
| `result.final_position` | `race_time` + kary | widoki, dane historyczne |
| `result.team_season_id` | kontrakt ważny w rundzie | dane historyczne nie mają kontraktów |
| `result.status = 'dsq'` | kara `disqualification` | filtrowanie wyników |
| `finance_transaction.amount` | `position_reward`, `contract`, `upgrade_category` | księga: kwota zamrożona w chwili operacji |

### Ograniczenia do wdrożenia

- `UNIQUE`: zespół raz w sezonie, kierowca raz w wyścigu, `(season_id, round_number)`, numer startowy w sezonie;
- najwyżej jeden `is_player` w sezonie; najwyżej dwóch kierowców zespołu w rundzie;
- `EXCLUDE`: nienakładające się kontrakty kierowcy;
- zgodność sezonu `race_id` i `team_season_id` w `result`, `upgrade_purchase`, `finance_transaction`;
- `upgrade_category`: dokładnie jedna z `strength_per_level`, `reliability_per_level`;
- `dsq` razem z karą `disqualification`; korekta nagrody po zmianie `final_position`;
- symulacja i kary tylko dla wyścigów z odpowiednim `status`.

## Dane z OpenF1

Pobierane jednorazowo osobnym skryptem do `sql/data.sql` (jeszcze nie powstał); aplikacja nie łączy się z [OpenF1](https://openf1.org/docs/).

- Zakres: zakończone sezony (np. 2023–2025), tylko sesje `Race`, bez sprintów.
- Źródła: `meetings`, `sessions`, `drivers`, `session_result`, `starting_grid`.
- Kontrakty z przypisań kierowców do zespołów w kolejnych wyścigach; `lap_count` i `base_lap_time` z wyników zwycięzców.
- Ręcznie: słowniki, kraje, `rain_probability`, siła bolidów i nowych kierowców, budżety, pensje; sezon gry jako fikcyjny kolejny sezon.
- Punkty z `position_reward` mogą różnić się od oficjalnych (brak sprintów i punktu za najszybsze okrążenie).

## Aplikacja

- Uniwersalny formularz CRUD dla każdej tabeli, oparty na metadanych JDBC.
- Ekrany: panel menedżera (skład, budżet, ulepszenia), przygotowanie wyścigu, wyniki z karami, klasyfikacje i statystyki z wykresami.
- Raporty: klasyfikacja kierowców, klasyfikacja konstruktorów, bilans finansowy zespołu, porównanie kierowców w sezonach historycznych.

**Nazewnictwo:** obiekty bazy i kod po angielsku, `snake_case`, tabele w liczbie pojedynczej, PK `<tabela>_id`, przedrostki `v_`, `fn_`, `trg_`; interfejs po polsku.

## Wymagania

| Poziom | Wymaganie | Realizacja |
|---|---|---|
| 3,0 | związki 1:N i N:M, widoki, FK, agregacje | model danych, widoki klasyfikacji |
| 3,0 | formularze dla wszystkich tabel, ≥ 3 raporty | formularz uniwersalny, raporty |
| 4,0 | widoki z `GROUP BY` i `HAVING` | klasyfikacje, kierowcy z ≥ 3 podiami, bilans finansów |
| 4,0 | walidacja, funkcje i wyzwalacze | `CHECK`, `UNIQUE`, `EXCLUDE`; `fn_prepare_race`, `fn_simulate_race`, przeliczanie klasyfikacji |
| 5,0 | rozszerzenie | finanse i ulepszenia, `fn_buy_upgrade`, księgowanie |
| 5,0 | role i uprawnienia | `organizer`, `manager`, `viewer` |

Do oddania: skrypt tworzący bazę od zera, dane przykładowe, dokumentacja według wzoru.
