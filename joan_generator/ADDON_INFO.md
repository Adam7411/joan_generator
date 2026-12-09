# Joan 6/13 AppDaemon Dashboard Generator — plik informacyjny

> Dokumentacja wewnętrzna dla utrzymania addona (Home Assistant Supervisor).  
> Repozytorium: https://github.com/Adam7411/joan_generator  
> Aktualna wersja w `config.json`: **1.5.9**

---

## Do czego służy add-on

**Generator plików `.dash`** dla **AppDaemon HADashboard**, zoptymalizowany pod ekrany **Visionect Joan 6 / Joan 13** (e-ink).

Add-on **nie zastępuje** AppDaemon — to osobny serwis z interfejsem web (Ingress na porcie **5000**), który:

1. Pobiera **listę encji i aktualne stany** z Home Assistant (API `/states`, obszary przez `/template`).
2. Umożliwia wizualny układ widgetów (siatka, drag & drop) w przeglądarce.
3. Generuje kod YAML `.dash` pod Joan (rozmiary, style e-ink, nawigacja między dashboardami).
4. Opcjonalnie zapisuje/odczytuje pliki przez **most AppDaemon** (`dash_saver.py` w AppDaemon 4.x).

**Podgląd dashboardu** pokazuje na kafelkach **żywe stany** z HA (np. `WŁĄCZONE`, `23.5 °C`) — dane z `entitiesData` / endpoint `GET /api/entities`, **nie** z API historii.

---

## Czego add-on NIE robi

- Nie uruchamia AppDaemon ani Joan Manager.
- Nie jest integracją Joan w HA Core — tylko narzędzie do tworzenia plików konfiguracyjnych AppDaemon.
- Analiza „częstotliwości encji” (badge baterii / e-ink) korzysta z **historii** — to dodatek pomocniczy; błąd historii nie blokuje podglądu stanów.

---

## Architektura (skrót)

```
[Przeglądarka / Ingress :5000]
        ↓
[Flask + Gunicorn — run.py]
        ↓
   ┌────┴────┐
   ↓         ↓
[Supervisor   [AppDaemon :5050
 /core/api]    dash_saver API]
   ↓
[Home Assistant Core]
```

| Komponent | Rola |
|-----------|------|
| `run.py` | Logika API, generowanie YAML, połączenie z HA |
| `templates/index.html` | UI generatora (~6k linii JS) |
| `run.sh` | Start Gunicorn, ładowanie `SUPERVISOR_TOKEN` |
| `build.json` | Obrazy bazowe Docker (`BUILD_FROM`) |
| `config.json` | Manifest addona dla Supervisora |

---

## Wymagania w Home Assistant

| Pole w `config.json` | Wartość | Znaczenie |
|----------------------|---------|-----------|
| `homeassistant_api` | `true` | Dostęp do API HA przez proxy Supervisora |
| `hassio_api` | `true` | API Supervisora (restart AppDaemon itd.) |
| `hassio_role` | `manager` | Uprawnienia do operacji na addonach |
| `ingress` | `true` | Panel w HA: `/app/local_joan_generator` |
| `init` | **`false`** | **Musi zostać false** — `init: true` bez pełnego s6 powoduje `s6-overlay-suexec: fatal: can only run as pid 1` |

### Konfiguracja użytkownika (opcje)

| Opcja | Zalecenie |
|-------|-----------|
| `manual_token` | **Zostaw puste** w normalnej instalacji HA. Supervisor wstrzykuje token automatycznie. Wypełniaj tylko przy uruchamieniu `run.py` poza Supervisorem (dev). Ręczny LLAT w add-onie często daje **403**. |
| `appdaemon_slug` | (opcjonalnie w options, jeśli dodane) domyślnie `a0d7b954_appdaemon` — slug folderu AppDaemon w `/addon_configs/`. |

---

## Autoryzacja API Home Assistant

Kolejność w `run.py` (`get_ha_auth_profiles` / `ha_api_request`):

1. **`SUPERVISOR_TOKEN`** + `http://supervisor/core/api` ← **właściwa ścieżka w add-onie**
2. `manual_token` + `http://homeassistant:8123/api` ← tylko fallback

Token Supervisora jest ładowany z:

- zmiennej środowiskowej `SUPERVISOR_TOKEN` / `HASSIO_TOKEN`, lub
- pliku `/run/s6/container_environment/SUPERVISOR_TOKEN` (w `run.sh` przed startem Gunicorn)

W logu po poprawnym starcie szukaj: `Supervisor token ready` / `SUPERVISOR_TOKEN available`.

---

## Endpointy HTTP (add-on)

| Endpoint | Opis |
|----------|------|
| `GET /` | Główny UI (encje wstrzyknięte w HTML) |
| `GET /api/entities` | Odświeżenie stanów encji + obszarów (JSON) |
| `GET /api/entity_frequency/<entity_id>` | Analiza zmian w historii (24h) — opcjonalnie |
| `GET /api/list_dashboards` | Lista plików `.dash` z AppDaemon |
| `POST /api/delete_dashboard` | Usuwa plik z `dashboards/` (most `delete_file`) |
| `POST /api/rename_dashboard` | Zmiana nazwy pliku (most `rename_file`) |
| `POST /api/duplicate_dashboard` | Kopiuje plik jako `*_copy.dash`, `*_copy2.dash`, … |
| `GET /api/dash_saver_capabilities` | Czy `dash_saver.py` ma `delete_file` / `rename_file` (wersja 1.6+) |
| `GET /api/read_dashboard/<filename>` | Odczyt pliku `.dash` |

---

## Most AppDaemon (`dash_saver`)

Add-on szuka endpointów na hoście `http://<slug_z_podkreślnikami>:5050`, np.:

- `/api/appdaemon/save_dash`
- `/api/appdaemon/list_dir`
- `/api/appdaemon/read_file`
- `/api/appdaemon/delete_file`
- `/api/appdaemon/rename_file`

Slug z `APPDAEMON_SLUG` (domyślnie `a0d7b954_appdaemon` → host `a0d7b954-appdaemon`).

Bez zainstalowanego skryptu w AppDaemon: zapis tylko ręczny (ścieżka w komunikacie: `/addon_configs/<slug>/dashboards/`).

---

## Pliki kluczowe przy zmianach

| Plik | Uwagi |
|------|--------|
| `build.json` | **Wymagany** — bez `build_from` build Docker pada: `BUILD_FROM should not be blank` |
| `Dockerfile` | `FROM $BUILD_FROM`, `CMD ["/app/run.sh"]` |
| `config.json` | Wersja, `arch`, flagi API, **`init: false`** |
| `run.sh` | Eksport tokena, `exec gunicorn` |
| `run.py` | Cała logika backendu |

Po zmianie wersji w `config.json` użytkownik musi **przebudować / zaktualizować** add-on w HA.

---

## Typowe problemy (checklist)

| Objaw | Przyczyna | Rozwiązanie |
|-------|-----------|-------------|
| Build failed `BUILD_FROM` blank | Brak `build.json` | Dodać `build_from` per arch |
| `s6-overlay-suexec: fatal` | `init: true` + `CMD run.sh` | Ustawić `init: false` |
| `no SUPERVISOR_TOKEN` + 403 | `manual_token` zamiast Supervisora | Wyczyścić `manual_token`, restart |
| Pusty podgląd / `---` na kafelkach | Brak `/states` (403) | Jak wyżej + Odśwież encje / `api/entities` |
| `API error 403` na badge | Historia — osobne uprawnienie | Nie mylić ze stanem; badge ukrywany przy 403 |
| AppDaemon bridge 404 | Brak `dash_saver` | Zainstalować skrypt w AppDaemon lub zapis ręczny |

---

## Historia napraw (2026-05-21)

1. **build.json** — naprawa instalacji Dockera.  
2. **Priorytet SUPERVISOR_TOKEN** — naprawa 403 i pustych encji.  
3. **`/api/entities`** + odświeżanie po imporcie `.dash`.  
4. **`init: true` → cofnięte** — naprawa crasha przy starcie.  
5. **`run.sh`** — ładowanie tokena z s6, `exec gunicorn`.

---

## Szybki test po wdrożeniu

1. Add-on **uruchomiony**, log bez `s6-overlay-suexec`.  
2. Log: `SUPERVISOR_TOKEN available` / `Supervisor token ready`.  
3. Ingress otwarty — **Liczba encji > 0** w panelu informacji.  
4. Import `max.dash` → podgląd pokazuje stany (nie same `---`).  
5. `manual_token` puste w konfiguracji.

---

## Dokumentacja AppDaemon (HADashboard)

Oficjalna dokumentacja formatu `.dash` i typów widgetów:

- **Skrót + mapowanie widgetów → linki:** [`APPDAEMON_REFERENCE.md`](APPDAEMON_REFERENCE.md)
- Główna strona: https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html
- Instalacja dashboardów: https://appdaemon.readthedocs.io/en/latest/DASHBOARD_INSTALL.html

---

*Ostatnia aktualizacja dokumentu: 2026-05-21 (sesja Cursor / joan_generator).*
