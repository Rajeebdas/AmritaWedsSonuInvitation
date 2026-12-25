<div align="center">

# 💍 Amrita weds Sonu

**An interactive Indian wedding invitation in a single HTML file**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![No build step](https://img.shields.io/badge/build-none-5b3358)
![Responsive](https://img.shields.io/badge/responsive-mobile%20%7C%20tablet%20%7C%20desktop-bf9b5a)

<img src="screenshots/demo.gif" width="300" alt="Curtains opening, names appearing and the date being scratched">

</div>

## ✨ Features

| Feature | What it does |
|---|---|
| 🎀 Curtain opening | Pull or tap the tassel to part the curtains, with sparkles and petals |
| ✍️ Bride-first names | Names appear letter by letter in a script font |
| 🪙 Scratch to reveal | Canvas scratch card for the wedding date, by finger, mouse or keyboard |
| ⏳ Live countdown | Days, hours, minutes and seconds |
| 📅 Add to calendar | Google Calendar link or `.ics` download, stored in UTC to avoid date shifts |
| 🖼️ Event cards | Swipe, drag or use arrows; built-in pictures back up the Cloudinary ones |
| 📍 Directions | Illustrated animated map and a Google Maps directions link |
| 🎵 Music support | Play/Pause button with fallback playback (song not included here) |

## 📸 Screens

| Curtains | Opening | Names |
|:---:|:---:|:---:|
| <img src="screenshots/01-curtains.png" width="240" alt="Closed curtains"> | <img src="screenshots/02-opening.png" width="240" alt="Curtains opening"> | <img src="screenshots/03-names.png" width="240" alt="Couple names"> |
| **Scratch card** | **Date revealed** | **Festivities** |
| <img src="screenshots/04-scratch.png" width="240" alt="Gold scratch card"> | <img src="screenshots/05-date.png" width="240" alt="Revealed date"> | <img src="screenshots/06-events.png" width="240" alt="Event cards"> |

| Reception | Venue |
|:---:|:---:|
| <img src="screenshots/07-reception.png" width="240" alt="Reception card"> | <img src="screenshots/08-venue.png" width="240" alt="Venue map"> |

### Desktop

<img src="screenshots/09-desktop.png" width="800" alt="Desktop view of the event cards">

## 🧭 Guest journey

```mermaid
flowchart TD
    A[Loader] --> B[Closed curtains]
    B -->|pull or tap tassel| C[Amrita weds Sonu]
    C --> D[Scratch card]
    D -->|enough scratched| E[Date, countdown, calendar]
    E --> F[Wedding festivities]
    F --> G[Our story]
    G --> H[Grand reception]
    H --> I[Venue and directions]
    I --> J[Closing message]
```

## 🏗️ How it works

```mermaid
flowchart LR
    subgraph file[index.html]
        S[CSS: layout, curtains, animations]
        D[Data: PHOTOS and EVENTS]
        A[Embedded fonts and backup pictures]
        J[JavaScript]
    end
    D --> J
    A --> J
    J --> K[Canvas: flowers and scratch layer]
    J --> L[IntersectionObserver: reveal and pause]
    J --> M[Calendar link and .ics]
    J -. if reachable .-> N[(Cloudinary and Pexels)]
    J --> I[Google Maps]
```

### Event picture fallback

```mermaid
sequenceDiagram
    participant Card
    participant File as Built-in copy
    participant CDN as Cloudinary
    Card->>File: show picture at once
    Card->>CDN: request picture
    alt loads
        CDN-->>Card: replace with CDN picture
    else fails
        Note over Card: keep built-in copy
    end
```

## 🎨 Design

| Colour | Hex | Use |
|---|---|---|
| ![](https://img.shields.io/badge/_-_-5b3358?style=flat-square) Plum | `#5b3358` | Headings, buttons |
| ![](https://img.shields.io/badge/_-_-bf9b5a?style=flat-square) Champagne gold | `#bf9b5a` | Borders, accents |
| ![](https://img.shields.io/badge/_-_-f8e1e4?style=flat-square) Blush | `#f8e1e4` | Background |
| ![](https://img.shields.io/badge/_-_-e9dff3?style=flat-square) Lavender | `#e9dff3` | Background |
| ![](https://img.shields.io/badge/_-_-fdf9f1?style=flat-square) Ivory | `#fdf9f1` | Cards |

**Fonts:** Great Vibes (names and headings), Cormorant Garamond (serif), Montserrat (small text).

## 🚀 Run it

```bash
git clone https://github.com/<your-username>/amrita-weds-sonu.git
cd amrita-weds-sonu
# open index.html in a browser
```

To publish: **Settings → Pages → Deploy from a branch → `main` / root**.

## 🛠️ Customise

- **Events and dates:** edit `EVENTS` in `index.html`
- **Story photos:** edit `PHOTOS`
- **Music:** set `SONG` to a base64 MP3 that you have the right to publish
- **Names, venue and calendar:** edit the page text and the `WED` object

## 📂 Structure

```
amrita-weds-sonu/
├── index.html
├── README.md
└── screenshots/
```

## ✅ Testing

Checked in Chromium at simulated phone, tablet and desktop sizes: tassel opening, scratch reveal, card scrolling, calendar file and picture fallback. Not yet verified on physical Android or iPhone devices.
