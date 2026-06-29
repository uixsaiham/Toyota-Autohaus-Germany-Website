# Toyota Autohaus Germany Website

A premium, interactive single-page web experience showcasing Toyota's latest vehicle models, electrification achievements, intelligent technologies, and localized dealer services in Germany.

---

## 🌟 Key Features

- **Dynamic Hero Section**: Editorial-style presentation of featured models with automatic specs cycle and cross-fading image transitions.
- **Interactive Vehicle Finder**: Fast filter panel by car category, drive type, budget, and availability.
- **Featured Model Showcase**: Touch-friendly horizontal model rail with interactive car tags, specific metrics, and configurations.
- **Electrification Achievements**: Interactive data panel showcasing Toyota's electric milestones with custom count-up metrics.
- **Service & Care**: Expandable custom accordion detailing the dealership's premium packages with synced visual reveals.
- **Interactive Dealer Map**: Custom localized Map integration showcasing closest dealerships (e.g., Toyota Göttingen) with real-time hours, team stats, and distance tracking.
- **Technology Showcase**: Interactive presentation of Toyota Safety Sense systems, complete with localized highlights.

---

## 🛠️ Architecture & Tech Stack

This project is built using a modern, lightweight declarative HTML templating system:

1. **HTML Template (`Toyota Autohaus.dc.html`)**: Defines the semantic layout and custom template bindings (such as `<sc-for>`, `<sc-if>`, `<x-dc>`, and custom style attributes like `style-hover`).
2. **Runtime Engine (`support.js`)**: A custom compiler and React-based lightweight runtime that parses the `<x-dc>` document, binds reactive logic state, evaluates expressions, and mounts the application onto the DOM.
3. **Vanilla CSS & Typography**: High-performance CSS transitions, layout styling, and premium web typography (utilizing Google Fonts *Inter* and *Cabinet Grotesk*).

---

## 📁 Project Structure

```
├── .gitignore                   # Ignore OS files, temp files, and local thumbnails
├── LICENSE                      # MIT Open-Source License
├── README.md                    # Project documentation
├── Toyota Autohaus.dc.html      # Main application page and templates
├── support.js                   # Declarative template runtime framework (bundled)
├── screenshots/                 # Preview images of key website components
│   ├── hero.png
│   └── dropdown.png
└── uploads/                     # Uploaded local media & vehicle images
```

---

## 🚀 Getting Started & Local Preview

Since the application runs via a client-side declarative compiler, you can preview it directly in any modern browser:

1. Clone or download the repository.
2. Open `Toyota Autohaus.dc.html` in your favorite web browser (double-click the file or drag it into a browser tab).
3. The page will load `support.js` and mount the interactive components automatically.

---

## 📄 License

This project is open-source and available under the terms of the [MIT License](LICENSE).
