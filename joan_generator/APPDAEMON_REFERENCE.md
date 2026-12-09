# AppDaemon / HADashboard — dokumentacja referencyjna

> Oficjalne źródło: [AppDaemon Read the Docs](https://appdaemon.readthedocs.io/en/latest/index.html)  
> Pełny indeks stron (TOC) ma setki kotwic — poniżej **tylko linki istotne dla Joan Generator**.

---

## Najważniejsze strony (start tutaj)

| Temat | URL |
|-------|-----|
| Spis treści | https://appdaemon.readthedocs.io/en/latest/index.html |
| Instalacja AppDaemon | https://appdaemon.readthedocs.io/en/latest/INSTALL.html |
| Konfiguracja (`appdaemon.yaml`) | https://appdaemon.readthedocs.io/en/latest/CONFIGURE.html |
| AppDaemon jako add-on HA | https://appdaemon.readthedocs.io/en/latest/ADDON.html |
| **Instalacja HADashboard** | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_INSTALL.html |
| **Tworzenie dashboardów (.dash)** | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html |
| Przykładowe dashboardy (GitHub) | https://github.com/home-assistant/appdaemon/tree/dev/conf/example_dashboards |
| REST / stream API | https://appdaemon.readthedocs.io/en/latest/REST_STREAM_API.html |

---

## DASHBOARD_CREATION — sekcje używane przez generator

Generator (`run.py` → `generate_joan_dash_yaml`) emituje YAML zgodny z formatem HADashboard. Przy zmianach widgetów sprawdź odpowiednią sekcję:

| Sekcja w docs | URL | Zastosowanie w Joan Generator |
|---------------|-----|-------------------------------|
| Main settings | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#main-settings | `title`, `columns`, `rows`, `widget_size` |
| Detailed widget definition | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#detailed-widget-definition | struktura wierszy `- entity:` |
| State and state text | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#state-and-state-text | `state_text`, `show_state` |
| Titles | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#titles | `title`, `title2`, style tytułów |
| Icons | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#icons | `icon`, `icon_on`, `icon_off` (MDI) |
| Navigate | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#navigate | `widget_type: navigate`, `dashboard:` |
| Widget reference (spis) | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#widget-reference | indeks typów |

### Typy widgetów generowane w `run.py`

| `widget_type` w YAML | Dokumentacja (kotwica) |
|----------------------|-------------------------|
| `switch` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#switch |
| `sensor` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#sensor |
| `light` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#light |
| `climate` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#climate |
| `cover` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#cover |
| `lock` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#lock |
| `fan` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#fan |
| `media_player` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#media-player |
| `person` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#person |
| `scene` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#scene |
| `script` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#script |
| `gauge` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#gauge |
| `clock` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#clock |
| `group` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#group |
| `input_boolean` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#input-boolean |
| `input_number` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#input-number |
| `input_select` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#input-select |
| `input_slider` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#input-slider |
| `input_text` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#input-text |
| `label` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#label |
| `reload` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#reload |
| `navigate` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#navigate |
| `binary_sensor` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#binary-sensor |
| `camera` | https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html#camera |

Ikony: [Material Design Icons](https://materialdesignicons.com/) (prefiks `mdi-` w plikach `.dash`).

---

## API (kontekst integracji HA)

| Dokument | URL | Uwaga |
|----------|-----|--------|
| HASS API Reference | https://appdaemon.readthedocs.io/en/latest/HASS_API_REFERENCE.html | encje w aplikacjach AppDaemon |
| AD API Reference | https://appdaemon.readthedocs.io/en/latest/AD_API_REFERENCE.html | API samego AppDaemon |
| HASS Tutorial | https://appdaemon.readthedocs.io/en/latest/HASS_TUTORIAL.html | podstawy integracji |

**Joan Generator** nie korzysta z AppDaemon API do stanów — pobiera stany bezpośrednio z **Home Assistant REST** (`/api/states` przez Supervisor). AppDaemon API (:5050) służy tylko do **zapisu/odczytu plików `.dash`** (most `dash_saver`).

---

## Ścieżki plików na HA (typowo)

| Zasób | Ścieżka |
|-------|---------|
| Konfiguracja AppDaemon | `/addon_configs/<appdaemon_slug>/` |
| Dashboardy HADashboard | `/addon_configs/<appdaemon_slug>/dashboards/*.dash` |
| `appdaemon.yaml` | w katalogu konfiguracji addona AppDaemon |

Domyślny slug w kodzie: `a0d7b954_appdaemon` (host Docker: `a0d7b954-appdaemon`).

---

## Pełny indeks TOC (219+ linków)

Jeśli potrzebujesz **wszystkich** kotwic z jednej strony (np. po scrapingu `DASHBOARD_CREATION.html`):

- Baza: `https://appdaemon.readthedocs.io/en/latest/DASHBOARD_CREATION.html`
- Kotwice: `#main-settings`, `#switch`, `#sensor`, … (ponumerowane w Sphinx jako `#id1`, `#id2` itd.)
- Źródło RST: https://appdaemon.readthedocs.io/en/latest/_sources/DASHBOARD_CREATION.rst.txt

Do codziennej pracy wystarcza tabela **„Typy widgetów”** powyżej — nie trzeba przechowywać całej tablicy 219 URL w repozytorium.

---

## Powiązane pliki w tym repo

- `ADDON_INFO.md` — opis addona Joan Generator (HA Supervisor, token, Ingress)
- `run.py` — funkcja `generate_joan_dash_yaml()` (logika YAML)
- `templates/index.html` — UI, podgląd stanów z HA, import/eksport `.dash`

---

*Ostatnia aktualizacja: 2026-05-21*
