# HCI: Traffic Incident Map Prototype

A Human–Computer Interaction coursework prototype for browsing and reporting traffic incidents. The interface combines a map with place search, an incident timeline, and a separate emergency-numbers page. This is an archived classroom project, not a live reporting or emergency service.

## Preview locally

From the repository root, run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/` in a browser. No package install or build step is required.

| File | Purpose |
| --- | --- |
| [`index.html`](index.html) | Main prototype with map, incident form, and timeline |
| [`index2.html`](index2.html) | Alternate layout for the map and timeline |
| [`map.html`](map.html) | Standalone map prototype |
| [`emergencycall.html`](emergencycall.html) | Archived emergency-numbers page |
| [`contactme.html`](contactme.html) | Original contact page |

## Project assets

- [`docs/screenshots/`](docs/screenshots/) contains the original UI captures.
- [`design/`](design/) contains the editable Photoshop logo files.
- [`images/`](images/) and [`THEA_files/`](THEA_files/) contain assets used by the original pages.

## Archive notes

The original HTML, CSS, and JavaScript are unchanged. Map and place search depend on the original Google Maps JavaScript API setup; live API access is not verified. Some original links and stylesheet paths point to files not present in the repository.
