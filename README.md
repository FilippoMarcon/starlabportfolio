# StarLab Portfolio

Un portfolio digitale moderno e interattivo per StarLab, progettato per mostrare progetti innovativi con un design spaziale e animazioni avanzate.

## 🌟 Caratteristiche

- **Design Moderno**: Interfaccia grafica premium con tema spaziale
- **Animazioni 3D**: Background interattivo con Three.js e particelle animate
- **GSAP Animations**: Transizioni fluide e scroll-triggered animations
- **Responsive Design**: Ottimizzato per tutti i dispositivi
- **Performance**: Ottimizzato per caricamento rapido e performance smooth
- **SEO Ready**: Struttura HTML semantica per miglior SEO

## 🚀 Tecnologie Utilizzate

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **3D Graphics**: Three.js per background animato
- **Animations**: GSAP (GreenSock) per animazioni avanzate
- **Build Tool**: Vite per sviluppo e build ottimizzata
- **Font**: Inter & Space Grotesk da Google Fonts

## 📦 Installazione

### Prerequisiti
- Node.js (v16 o superiore)
- npm o yarn

### Setup

1. **Clona il repository**:
   ```bash
   git clone [repository-url]
   cd starlab-portfolio
   ```

2. **Installa le dipendenze**:
   ```bash
   npm install
   ```

3. **Avvia il server di sviluppo**:
   ```bash
   npm run dev
   ```

4. **Build per produzione**:
   ```bash
   npm run build
   ```

5. **Anteprima della build**:
   ```bash
   npm run preview
   ```

## 🎨 Personalizzazione

### Colori
I colori principali sono definiti in `:root` nel file `style.css`:
- `--primary-color`: #6366f1 (viola primario)
- `--secondary-color`: #8b5cf6 (viola secondario)
- `--accent-color`: #06b6d4 (azzurro accento)

### Contenuti
- **Progetti**: Modifica i dettagli dei progetti nella sezione `#projects` in `index.html`
- **Testi**: Aggiorna i testi nella sezione `#about` per informazioni su StarLab
- **Contatti**: Modifica le informazioni di contatto nella sezione `#contact`

### Immagini
Le immagini dei progetti utilizzano placeholder da Unsplash. Per sostituirle:
1. Aggiungi le tue immagini nella cartella `assets/images/`
2. Aggiorna i percorsi `src` nelle card dei progetti

## 📱 Responsive Breakpoints

- **Desktop**: 1200px+
- **Tablet**: 768px - 1199px
- **Mobile**: < 768px

## 🎯 Funzionalità Avanzate

### Animazioni
- **Preloader**: Animazione stellare iniziale
- **Hero**: Testo che appare con effetto slide-up
- **Scroll**: Navbar che si nasconde durante lo scroll verso il basso
- **Parallax**: Effetto parallax sulla hero section
- **Counter**: Contatori animati nella sezione about
- **Hover Effects**: Animazioni su hover per card e pulsanti

### Interazioni
- **Smooth Scroll**: Navigazione fluida tra sezioni
- **Mobile Menu**: Hamburger menu per dispositivi mobili
- **Form Handling**: Gestione del form di contatto con feedback visivo
- **Cursor Effect**: Effetto cursore personalizzato

## 🔧 Ottimizzazioni

### Performance
- Code splitting con Vite
- Immagini ottimizzate e lazy loading
- Animazioni GPU-accelerated
- Minificazione automatica in produzione

### SEO
- Meta tags ottimizzati
- Struttura semantica HTML5
- Schema.org markup ready
- Open Graph tags per social sharing

## 📁 Struttura del Progetto

```
starlab-portfolio/
├── index.html          # Homepage principale
├── style.css          # Stili principali
├── main.js           # JavaScript principale
├── vite.config.js    # Configurazione Vite
├── package.json      # Dipendenze e scripts
└── README.md        # Questo file
```

## 🤝 Contributi

Contributi sono benvenuti! Per modifiche:

1. Fork il progetto
2. Crea un branch per la tua feature (`git checkout -b feature/AmazingFeature`)
3. Commit le tue modifiche (`git commit -m 'Add AmazingFeature'`)
4. Push al branch (`git push origin feature/AmazingFeature`)
5. Apri una Pull Request

## 📄 Licenza

Questo progetto è sotto licenza MIT. Vedi il file `LICENSE` per dettagli.

## 📞 Supporto

Per domande o supporto:
- Email: hello@starlab.com
- Issues: [GitHub Issues](https://github.com/starlab/portfolio/issues)

---

**StarLab Portfolio** - Innovazione Digitale Illimitata ✨