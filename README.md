# MetRickyOverlays

OBS browser-source overlays for Meteorologist Ricky Matthews (Hampton Roads, VA).

| File | What it is |
|---|---|
| `hampton-roads-alerts-ticker.html` | Alerts ticker for OBS; hides when there are no active alerts |
| `Warning-Scroll-OBS-Layer.html` | Full-screen layer cycling active tornado / severe t-storm warnings |
| `hampton-roads-wx-board.html` | Full-screen board: max wind gusts, rainfall, current conditions (`?chroma=1`, `?units=kt`, `?refresh=`, `?rows=`, `?cards=`, `?page=`) |
| `sewells-point-water-level.html` | Sewells Point (NOAA 8638610) water level page: observed, astro tide and NWS forecast, flood-stage banner. Live at https://wxrjm.github.io/MetRickyOverlays/sewells-point-water-level.html (`?h=12` sets hours shown) |
| `Storm-Path-Impact.html` | Graphic of neighborhoods, mobile home parks, schools, shopping and other places inside an active tornado / severe t-storm / flash flood warning polygon, with category tabs and arrival times. Add `?obs=1` for an OBS layer that cycles warnings and tabs (`&states=VA,NC`, `&events=TOR,SVR,FFW`, `&cycle=10`, `&tabs=0`, `&eta=0` hides arrival times) |
| `Warning-Dashboard-OBS-Layer.html` | Full-screen warning board of all active NWS alerts, ranked by severity, with WEA phone alerts as an option. Click an alert for a full-screen graphic with map and radar. Clean on air: press `C` (OBS Interact) or double-click the header to show the toggle bar. Options: `?area=hr\|va\|vanc\|us`, `?wea=0`, `?cats=tor,svr,...`, `?autoclose=30`, `?test=1` |
| `One-Box-OBS-Layer.html` | 1 large see-through video box (`?shape=wide` or `full`) |
| `Double-Box-OBS-Layer.html` | 2 see-through video boxes (`?shape=tall` or `wide`) |
| `Three-Box-OBS-Layer.html` | 3 see-through video boxes (`?style=feature` or `equal`) |
| `Quad-Box-OBS-Layer.html` | 4 see-through video boxes in a 2x2 grid (`?shape=wide` or `full`) |
| `Radar-Camera-OBS-Layer.html` | Large see-through radar box with a camera box bottom right (radar width and camera size via the menu sliders, or `?rw=1440&cam=480`). Source order: layer, camera, radar |
| `Radar-Side-Camera-OBS-Layer.html` | See-through radar box with the camera box beside it on the right (`?cam=480`, `?pos=bottom`, `middle` or `top`) |
| `Stream-Standby-OBS-Layer.html` | Stream standby screen with looping radar sweep and logo; works offline. `?title=Starting%20Soon` changes the headline (default Stand By) |
| `Starting-Soon-OBS-Layer.html` | Same as the standby screen with a Starting Soon headline |
| `Radar-Loop-OBS-Layer.html` | Looping radar sweep with logo and Meteorologist Ricky Matthews only |
| `Dominion-Outage-Map-Banner.png` | Outage map banner image |

Box layers: put video sources **below** the layer. Move the mouse and click the gear for options (top bar on/off, names, layout, ticker height), then **Copy OBS URL**.

## Use on any PC
Download the files, then in OBS add a **Browser Source** → check **Local file** → pick the `.html`. Size 1920x1080.
