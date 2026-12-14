# FieldDogWater Official Download Website

Official bilingual download landing page for **FieldDogWater（田園犬喝水）** on iOS and Android, featuring Dahuang the countryside dog, clear water blue & countryside green visual theme, and mobile-first responsive design.

## Repository

`chunchiech/fielddogwater-download` *(local build; GitHub remote & GitHub Pages deployment pending)*

## Official Links

- **iOS (App Store):** https://apps.apple.com/tw/app/fielddogwater-water-tracker/id6804364875
- **Android (Google Play):** https://play.google.com/store/apps/details?id=com.andy.fielddogwater
- **Privacy Policy:** https://chunchiech.github.io/FieldDogWater-Support/privacy.html
- **Support Center:** https://chunchiech.github.io/FieldDogWater-Support/

## Project Structure

```text
fielddogwater-download/
├── index.html
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── main.js
│   └── images/
│       ├── app-icon.png
│       ├── mascot-dahuang.png
│       ├── screen-home.png
│       ├── screen-dogs.png
│       └── screen-stats.png
├── .github/
│   └── workflows/
│       └── pages.yml
└── README.md
```

## Local Preview

```bash
cd /Users/andy/GitHub/fielddogwater-download
python3 -m http.server 8080
```

Open `http://localhost:8080` in a browser (or `?lang=en` / `?lang=zh-Hant` to preview a specific language).
