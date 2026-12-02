# Przegląd gotowości do kontrybucji upstream

**Data:** 2026-12-02 (aktualizacja poprawek: 2026-12-02)  
**Fork:** [pafeeu/narwal-integration](https://github.com/pafeeu/narwal-integration) (`main`, v**0.10.13** po scrubie)  
**Upstream:** [nadavbau/narwal-integration](https://github.com/nadavbau/narwal-integration) (`main`, v0.10.2 @ `01fda86`)  
**Zakres diffu (przed scrubem):** `upstream/main...origin/main` — **2 commity**, **+5732 / −56**, **46 plików**  
**Werdykt:** **gotowe po zmianach** (nie wrzucać monolitowego PR „jak stoi”)

### Numeracja wersji forka vs upstream

Fork trzyma własną serię patchy (`0.10.11` → `0.10.12` → **`0.10.13`**). Przy PR do
`nadavbau/narwal-integration` **nie** przenosić numeru forka: ustawić kolejny patch względem
aktualnego `main` upstreamu (dziś **0.10.2 → 0.10.3**, albo inną wartość uzgodnioną z
maintainerem / względem otwartych PR).

### Status scrubu (zastosowane na forkach)

| Problem z przeglądu | Status |
|---------------------|--------|
| `cloud.py` podwójne `field` | naprawione |
| Brak importu `ConfigEntry` / `ThingCoordinator` | naprawione |
| Nazwy `Bx3*` → `Thing*` | naprawione |
| Martwe importy (`WATER_BY_LEVEL`, testy) | naprawione |
| Thing fault EN+PL spójne (`16`, `24`, `unknown_fault` + `no_error` w translations) | zweryfikowane |
| Wersja forka | **0.10.13** |

---

## 1. Upstream: identyfikacja i konwencje

### Identyfikacja

| Źródło | Wynik |
|--------|--------|
| GitHub fork parent (`pafeeu/narwal-integration`) | `nadavbau/narwal-integration` |
| `codeowners` w `manifest.json` | `@nadavbau` |
| Pole `documentation` w manifescie | `https://github.com/nadavbaumer/narwal-ha` — **HTTP 404** (istnieje już w upstreamie; nie wprowadzone przez nas) |
| Licencja | MIT (`Copyright (c) 2026 Nadav Baumer`) |
| DCO / CLA / commit sign-off | brak (`web_commit_signoff_required: false`) |

Repozytorium `nadavbaumer/narwal-ha` nie istnieje. Kanoniczny upstream to **`nadavbau/narwal-integration`**.

### Dokumentacja kontrybucji

- **Brak** `CONTRIBUTING.md`, szablonów issue/PR, `CODE_OF_CONDUCT`, CHANGELOG.
- Konwencje wynikają z `CLAUDE.md`, `.cursor/rules/*`, historii commitów i CI.
- Komunikaty: **Conventional Commits** (`feat:`, `fix:`, `chore:`, …) — nasze commity już to spełniają.
- Wersjonowanie: bump patch w `custom_components/narwal/manifest.json`; release/tag tworzy workflow przy pushu na `main` (nie tagować ręcznie).
- Brak osobnego CHANGELOG — notatki release generuje GitHub (`--generate-notes`).

### CI / lintery / walidacja

Upstream CI (`.github/workflows/tests.yml`) na PR:

1. `pip install -r requirements_test.txt`
2. `pytest -q` (Python **3.14**)
3. `node --check` na karcie Lovelace

**Nie ma** w CI: ruff, black, flake8, mypy, pre-commit, hassfest, HACS validate.  
`hacs.json` istnieje (HA ≥ 2025.3.0). Lokalnie hassfest/HACS action nie uruchomiono (brak Dockera w środowisku review).

### Ostatnie zmerge’owane PR-y (maintainer = autor)

| # | Tytuł | Skala | Data |
|---|--------|-------|------|
| 15 | `fix: reliable commands (QoS 0…)` | +665/−79, 16 plików | 2026-11-14 |
| 12 | `feat: find robots automatically…` | +371/−170, 11 plików | 2026-11-13 |
| 11 | `feat: full Narwal app parity…` | **+5264/−2575**, 44 pliki | 2026-11-13 |

Maintainer akceptuje **duże, tematyczne PR-y** (nawet wielotysięczne), ale historycznie **tylko własne**. Styl: Conventional Commits, opis z dowodami/testami, bump wersji w tym samym PR.

### Aktywność maintainera i PR-y zewnętrzne

- Ostatni push: **2026-11-14**; ostatni komentarz maintainera ok. **2026-11-14** (#6, #9).
- Otwarte issue bez odpowiedzi (#17–#19, listopad 2026).
- **Żaden zewnętrzny PR nie został zmerge’owany** (kontrybutorzy GitHub: `nadavbau`, `nadav13`).
- Otwarte PR-y zewnętrzne bez review:
  - **#16** dust bag sensors (alexrobinett, 2026-11-14)
  - **#14** Freo X Plus (Behike, 2026-11-14) — najbliższy analog naszego PR (nowy model)
  - **#4** fan offset Freo Z (Rumlik, od 2026-05-24, bez komentarzy)
- Zamknięte bez merge (#6–#8); #6 uznane za supersedowane przez #15 po późnej odpowiedzi maintainera.

**Wniosek:** projekt żywy pod kątem kodu maintainera, ale **wolny / nieprzewidywalny wobec PR-ów zewnętrznych**. Duży PR „w ciemno” ma niską szansę na szybką reakcję; **najpierw issue**.

---

## 2. Dobre praktyki OSS a ten fork

| Praktyka | Zastosowanie tutaj |
|----------|-------------------|
| Najpierw issue / uzgodnienie zakresu | **Wymagane** — Freo S to nowy protokół; analogiczny #14 (X Plus) wisi bez review |
| Małe, skupione PR-y | Diff ~5,7k linii to za dużo jako jeden zewnętrzny dump; rozbić (patrz §5). Maintainer sam merge’uje duże PR-y, więc ewentualnie jeden PR *po* akceptacji w issue |
| Dopasowanie stylu | Conventional Commits OK; nazewnictwo `Bx3*` vs `Thing*` do ujednolicenia; nie dodawać ruff/pre-commit „przy okazji” |
| Testy | Mamy mocny zestaw Freo S + istniejące testy upstream nadal przechodzą — to duży atut |
| Bez niezwiązanych zmian | Wersja 0.10.12 (skok z 0.10.2), `pl.json`, przykłady PL w fixture’ach — do świadomego odfiltrowania / uzasadnienia |
| Bez sekretów / PII | OK (patrz §4); nazwy pokoi PL w fixture’ach są generyczne |
| Licencja MIT | Zachować copyright Baumer; nasze dodatki pod MIT |
| DCO/CLA | Brak — wystarczy zwykły PR |

---

## 3. Klasyfikacja zmian (`upstream/main...main`)

**Uwaga kontekstowa:** room-level cleaning (`clean_area` / `clean_rooms`) **już jest w upstreamie** (protobuf / Freo X Ultra). Nasz diff to głównie **Freo S / ThingModel**, nie „dopisanie room clean do X Ultra”.

### (a) Ogólnie użyteczne (kandydaci upstream)

| Obszar | Pliki / zakres |
|--------|----------------|
| Wykrywanie ThingModel w cloud API (`product_group`, `switch_to_robothings`) | `narwal_client/cloud.py`, `config_flow.py`, `const.entry_protocol` |
| Klient + protokół ThingModel JSON | `narwal_client/thing_client.py`, `thing_protocol.py` (**nowe**) |
| Coordinator Freo S | `thing_coordinator.py` (**nowy**) |
| Rozgałęzienie setupu protobuf vs thing | `__init__.py`, platformy (`vacuum`, `sensor`, `binary_sensor`, `select`, `number`, `button`, `camera`, `switch`) |
| Encje / vacuum Freo S, clean rooms, suction/water | `vacuum.py`, `entity.Bx3Entity`, select/number |
| Fault codes 16 (`robot_trapped`), 24 (`dock_not_found`) + unknown | `error_codes.py`, `strings.json`, `translations/en.json` |
| Usługi harmonogramów | `services.yaml`, handlery w `thing_coordinator.py` |
| Karta Lovelace: tryby z encji, ukrycie locate, water_level | `frontend/narwal-vacuum-card.js` |
| Testy + fixture’y z capture’ów | `tests/test_freo_s*.py`, `tests/fixtures/freo_s/*`, rozszerzenia `conftest` / `test_config_flow` |
| Dokumentacja modelu Freo S (EN) | fragmenty `README.md` |
| Skrypt live (wzorowany na istniejących `scripts/`) | `scripts/freo_s_live.py`, wzmianka w `scripts/README.md` |

### (b) Specyficzne dla forka / do wycięcia lub osobnej decyzji

| Element | Dlaczego |
|---------|----------|
| `manifest.json` **0.10.12** (upstream: **0.10.2**) | Numeracja forka; na upstreamie powinien być kolejny patch (**0.10.3**, ewentualnie uzgodniony z maintainerem względem otwartych PR) |
| `translations/pl.json` (cały plik) | Upstream ma tylko `en.json`; PL jest wartościowe, ale najlepiej **osobny PR** lub za zgodą |
| Komunikaty `"pl": …` w `THING_FAULT_MESSAGES` (`error_codes.py`) | Upstream trzyma `ERROR_MESSAGES` po angielsku; PL lepiej tylko w `translations/pl.json` |
| Przykłady PL w `services.yaml` (`Kuchnia`) i nazwy pokoi w fixture’ach | Nie są sekretami; dla „neutralnego” upstreamu można zangielszczyć przykłady (`Kitchen`, …) |
| Notatki hostingu / `docker exec … /config/scripts/…` w README | Przydatne, ale „ops-specific”; skrócić do uniwersalnego opisu |
| Ten dokument `docs/upstream-review.md` | **Nie** wysyłać upstream |

### (c) Refaktory / odstępstwa od konwencji autora

| Problem | Gdzie | Uwagi |
|---------|-------|--------|
| Prefiks **`Bx3*`** vs reszta **`Thing*`** | `entity.py` (`Bx3Entity`), `sensor.py`, `binary_sensor.py`, `vacuum.py`, `select.py`, `number.py` | Upstream nie używa kodów produktowych w nazwach klas (`NarwalEntity`, `NarwalCoordinator`). Lepiej `ThingEntity` / `ThingVacuum` |
| Duplikacja ścieżek encji w tych samych plikach platform | `vacuum.py`, `sensor.py`, … | Akceptowalne jak feature flag, ale inflacja plików; rozważenie `thing_*.py` tylko jeśli maintainer woli — na razie mirror istniejącego układu jest OK |
| Brak importu `ThingCoordinator` przy adnotacjach | `binary_sensor.py:86,94,103,112` | Ruff **F821**; runtime OK przez `from __future__ import annotations`, styl niespójny z `sensor.py` / `vacuum.py` |
| Brak importu `ConfigEntry` | `config_flow.py:196` | Ruff **F821** |
| `from dataclasses import dataclass, field, field` | `narwal_client/cloud.py:9` | Ruff **F811** — oczywisty błąd wprowadzony w naszym diffie |
| Nieużywane importy | `vacuum.py:34` (`WATER_BY_LEVEL`); testy Freo S | Ruff **F401** |
| PL wewnątrz warstwy protokołu | `error_codes.THING_FAULT_MESSAGES` | Odstępstwo od EN-only tabeli J4 |
| `documentation` URL 404 | `manifest.json` | **Preexisting** w upstreamie; nie blokuje naszego PR, ale warto wspomnieć maintainerowi |

Ruff na całym drzewie: upstream baseline ~23 findings; nasze zmienione pliki ~47 (część to ten sam styl co upstream: BLE001, RUF012, I001). **Upstream nie egzekwuje ruff** — krytyczne są prawdziwe błędy (F811, F821, martwe importy), nie „wyczyszczenie całego repo”.

---

## 4. Weryfikacja: testy, lintery, sekrety

### Testy (lokalnie, jak CI)

| Sprawdzenie | Wynik |
|-------------|--------|
| Python | **3.14.10** + `requirements_test.txt` |
| Pełne `pytest -q` (nasz kod + testy upstream: integration / wake / publish / config_flow) | **61 passed** |
| `node --check` karty Lovelace | OK |
| hassfest / HACS action | **nie uruchomione** (brak Dockera); ręczna sanity: manifest + `hacs.json` + `strings.json == translations/en.json` OK |
| Ruff (nie w CI upstream) | 47 issues na plikach z diffu; krytyczne poniżej |

### Konkretne problemy (file:line)

Do poprawy **przed** PR upstream (nie naprawiane w tym review):

1. `custom_components/narwal/narwal_client/cloud.py:9` — podwójne `field` w imporcie (**F811**).
2. `custom_components/narwal/config_flow.py:196` — użycie `ConfigEntry` bez importu (**F821**).
3. `custom_components/narwal/binary_sensor.py:86,94,103,112` — `ThingCoordinator` w adnotacjach bez importu (**F821**).
4. `custom_components/narwal/vacuum.py:34` — nieużywany import `WATER_BY_LEVEL` (**F401**).
5. `tests/test_freo_s.py:24,27` — nieużywane `delete_schedule_id`, `upsert_one_time`.
6. `tests/conftest.py:233,235` — nieużywane `Path`, `apply_thing_message`.
7. Niespójne nazewnictwo `Bx3*` vs `Thing*` (wiele klas w `entity.py` / platformach) — ryzyko review nitów.
8. `manifest.json` wersja **0.10.12** vs upstream **0.10.2** — przy PR ustawić sensowny kolejny patch upstreamu.
9. `translations/pl.json` + `"pl"` w `error_codes.py` — świadomie oddzielić / uzgodnić.
10. `manifest.json` → `documentation` 404 (`nadavbaumer/narwal-ha`) — preexisting; nie mieszać w feature PR bez uzgodnienia.

### Sekrety / dane osobowe w diffie

| Skan | Wynik |
|------|--------|
| JWT / tokeny / hasła | brak |
| E-maile | tylko placeholdery (`you@example.com`, `user@example.com`) |
| Device ID | placeholdery (`"c"*32`, `"f"*32`) lub redakcja w `freo_s_live._redact` |
| Ścieżki `/home/…`, `/Users/…`, dane autora | brak |
| Fixture’y | product key publiczny `ZTM5lnVgLG`; nazwy pokoi PL generyczne (Kuchnia, Salon, …); mapa zastąpiona tiny gzip |

**Brak wycieku sekretów.** Dobre praktyki jak w upstreamowym #16 (zerowanie UUID) są zachowane.

---

## 5. Propozycja podziału na PR-y upstream

Kolejność celowo od „łatwego do przełknięcia” do „dużego feature”.

| # | Proponowany tytuł | Zakres | Uwagi |
|---|-------------------|--------|--------|
| 0 | *(issue, nie PR)* „Freo S / BX3 ThingModel support?” | Opis modelu, product key `ZTM5lnVgLG`, różnica protobuf vs `/thing/…`, link do forka, oferta PR, pytanie o preferowany rozmiar | **Pierwszy krok** |
| 1 | `fix: import field once in cloud.NarwalDevice` | Tylko `cloud.py:9` (+ ewentualnie małe testy device list z `product_group`) | Mikro-PR budujący zaufanie; opcjonalnie połączyć z #2 |
| 2 | `feat: detect ThingModel devices from cloud device list` | `cloud.py` flagi, `NarwalDevice.product_group` / `thing_model`, testy config_flow discovery | Bez pełnego stacku Thing |
| 3 | `feat: add Freo S ThingModel MQTT client and protocol` | `thing_client.py`, `thing_protocol.py`, `error_codes` (EN), `tests/test_freo_s_protocol.py` + fixtures | Bez HA entities |
| 4 | `feat: Freo S entities, coordinator, and Lovelace card support` | `thing_coordinator.py`, `__init__`, platformy, card, EN strings/translations, integration tests `test_freo_s.py` | Główny feature; wersja → `0.10.3` (lub uzgodniona) |
| 5 | `feat: Freo S schedule services` | `services.yaml`, handlery, dokumentacja akcji | Może wejść w #4 jeśli maintainer woli jeden PR |
| 6 | `docs: Freo S live script and README` | `scripts/freo_s_live.py`, README (bez notatek hostingowych forka) | |
| 7 | `feat: add Polish translations` | `translations/pl.json` (+ przeniesienie PL z `error_codes`) | Opcjonalny |

**Alternatywa:** po pozytywnym issue — **jeden** PR jak #11 (`feat: add Narwal Freo S ThingModel support`), ale dopiero po scrubie z §3b/§4 i z wersją `0.10.3`.

### Co wyciąć z paczki upstream

- Skok wersji forka `0.10.11`/`0.10.12` → jeden bump względem aktualnego upstreamu.
- `docs/upstream-review.md` (ten plik).
- Ewentualnie `pl.json` (osobno).
- Nadmiarowe szczegóły Docker/HA-container w README, jeśli maintainer woli krócej.
- Martwe importy / `field, field` / brakujące importy typów.

---

## 6. Werdykt i rekomendowany pierwszy krok

### Werdykt: **gotowe po zmianach**

Kod Freo S jest **merytorycznie wartościowy**, pokryty testami (**61 passed**, w tym regresja ścieżki protobuf), bez sekretów, w stylu Conventional Commits i z architekturą trzymaną z dala od protobuf clienta. **Nie nadaje się do wrzucenia „w całości jak na fork main”**, bo:

1. Maintainer **nie merge’uje** zewnętrznych PR-ów (w tym podobnego wsparcia innego modelu #14).
2. Diff jest monolityczny (~5,7k LOC) i miesza feature z artefaktami forka (wersja, PL).
3. Są drobne defekty jakości (F811/F821) do ogarnięcia przed review.
4. Nazewnictwo `Bx3*` odbiega od konwencji `Narwal*`/`Thing*`.

### Rekomendowany pierwszy krok

1. **Otworzyć issue** na `nadavbau/narwal-integration` (nie PR), po angielsku: Freo S / BX3, ThingModel, krótkie „co działa”, oferta testów, pytanie czy woli jeden PR czy serię, wzmianka że mamy działający fork.
2. Równolegle na forkach: scrub §4 (importy, wersja, nazewnictwo) — **bez** pushowania na upstream, dopóki issue nie dostanie sygnału.
3. Jeśli brak odpowiedzi ~2–4 tygodnie: delikatny ping; świadomość, że #4 czeka od maja — sukces niegwarantowany.
4. **Nie** otwierać PR upstream bez wcześniejszego kontaktu; **nie** tagować/releasować na upstreamie.

---

## 7. Metadane review

| Pozycja | Wartość |
|---------|---------|
| Upstream tip | `01fda86` — `fix: reliable commands… (#15)` |
| Nasz tip | `64b648b` — `feat: Freo S ThingModel fault 16… (#2)` |
| Commity do przodu | 2 (`63df47c`, `64b648b`) |
| Commity do tyłu | 0 |
| Test runner | CPython 3.14.10, `pytest-homeassistant-custom-component` z `requirements_test.txt` |
| Ten dokument | tylko na fork `pafeeu/narwal-integration`, gałąź review |
