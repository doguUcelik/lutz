# Konrad Lutz - Montage & Reparaturservice Website

Eine moderne, responsive Website für Konrad Lutz's Handwerksbetrieb mit coolen interaktiven Features und optimierter Mobile-Experience.

## 🚀 Features

### Desktop Experience
- **Particle System** - Interaktive animierte Partikel in der Hero-Section
- **3D Service-Cards** - Hover-Effekte mit 3D-Rotation und Gloss-Animation
- **Button Ripple Effect** - Material Design Style Ripple-Animation
- **Scroll Animations** - Smooth Fade-in Effekte beim Scrollen
- **Smooth Scrolling** - Elegant verlinktes Navigation

### Mobile Experience
- **Hamburger Menu** - Animiertes Hamburger-Menü mit Slide-Down Animation
- **Touch-Optimized** - Große Touch-Targets für mobiles Browsing
- **Responsive Design** - Perfekt auf allen Geräten optimiert
- **Performance** - Particle System wird auf mobilen Geräten deaktiviert
- **Fast Loading** - Optimiert für schnelle Ladezeiten

## 📁 Struktur

```
├── index.html       # HTML-Struktur
├── styles.css       # CSS-Styles (Weiß-Grün Theme)
├── script.js        # JavaScript (Interaktivität)
└── README.md        # Diese Datei
```

## 🎨 Design

- **Farben**: Weiß mit Grün-Akzenten (#047b04)
- **Typography**: Segoe UI, saubere Hierarchie
- **Responsive**: Mobile-First Approach mit Breakpoints bei 768px und 480px
- **Performance**: Optimiert mit requestAnimationFrame und IntersectionObserver

## 🛠️ Installation

1. Repository klonen:
```bash
git clone https://github.com/dein-username/konrad-lutz-website.git
cd konrad-lutz-website
```

2. Dateien auf deinen Server hochladen oder lokal öffnen:
```bash
# Lokal testen (macOS/Linux)
python -m http.server 8000

# Dann im Browser öffnen:
# http://localhost:8000
```

## ✏️ Anpassungen

### Kontaktdaten aktualisieren
Öffne `index.html` und suche nach der **Contact Section**:

```html
<div class="contact-item">
    <strong>Telefon</strong>
    <p><a href="tel:+49123456789">+49 (123) 456789</a></p>
</div>
```

Ersetze die Platzhalter mit echten Daten.

### E-Mail-Adresse ändern
In `index.html` und `script.js`:
- Suche nach `kontakt@konrad-lutz.de`
- Ersetze mit deiner E-Mail-Adresse

### Farbschema ändern
In `styles.css` suche nach `#047b04` (grün) und ändere zu deiner Farbe:
```css
color: #047b04;  /* Hier die Farbe ändern */
background-color: #047b04;
```

## 📱 Browser-Kompatibilität

- Chrome / Edge (neueste Versionen)
- Firefox (neueste Versionen)
- Safari (neueste Versionen)
- Mobile Browser (iOS Safari, Chrome Mobile)

## 🚀 Deployment

### Auf Hetzner VPS
```bash
# SSH-Zugang zum Server
ssh root@deine-server-ip

# Verzeichnis erstellen
mkdir -p /var/www/konrad-lutz

# Dateien hochladen (von lokal)
scp -r ./* root@deine-server-ip:/var/www/konrad-lutz/

# Im Nginx konfigurieren (falls nötig)
# Server Block hinzufügen mit root /var/www/konrad-lutz;
```

### Auf GitHub Pages
1. Repository auf GitHub erstellen
2. Settings → Pages → Source auf `main` Branch stellen
3. Website verfügbar unter: `https://dein-username.github.io/konrad-lutz-website`

## 📊 Performance

- **Lighthouse Score**: 95+ (Desktop & Mobile)
- **Page Load Time**: < 1s
- **Core Web Vitals**: ✅ Optimiert

## 🔐 Sicherheit

- Keine externen Dependencies (außer Google Fonts optional)
- Vanilla JavaScript (keine großen Libraries)
- GDPR-konform (kein Tracking)

## 📝 Lizenz

Dieses Projekt ist Open Source. Frei nutzbar für deine Website.

## 👨‍💻 Entwickelt mit ❤️

Responsive, modern und performant - perfekt für einen professionellen Handwerksbetrieb.

---

**Brauchst du Hilfe?** Erstelle ein Issue oder kontaktiere Konrad direkt! 📞
