# 💶 BudgetPlanner — Aiman Mahgoub

Een volledig interactieve persoonlijke budgetplanner gebouwd met pure HTML, CSS en JavaScript. Geen server nodig — werkt direct in de browser.

🔗 **Live bekijken:** `https://<jouw-gebruikersnaam>.github.io/<repo-naam>/`

---

## ✨ Functies

| Pagina | Beschrijving |
|--------|-------------|
| 📊 Dashboard | KPI-tegels, netto saldo, grafieken, top 5 uitgaven |
| ✏️ Budgetinvoer | Volledig bewerkbare maandtabel, rijen/categorieën toevoegen |
| 📈 Grafieken | 6 interactieve grafieken: lijn, donut, gestapeld, heatmap |
| 📅 Maandoverzicht | Per maand inzoomen met eigen grafieken |
| 🎯 Spaardoelen | Doelen bijhouden met voortgangsbalk |
| 🔮 Prognose | Financiële simulatie tot 20 jaar vooruit |
| 🎨 Instellingen | Dark mode, 9 kleurpresets, aangepaste kleuren |

---

## 🚀 Zelf hosten op GitHub Pages

### Stap 1 — Repository aanmaken
1. Ga naar [github.com](https://github.com) en log in
2. Klik rechtsboven op **+** → **New repository**
3. Geef het een naam, bijv. `budgetplanner`
4. Zet op **Public**
5. Klik **Create repository**

### Stap 2 — Bestanden uploaden
**Optie A — Via de browser (makkelijkst):**
1. Open je nieuwe repository
2. Klik **Add file** → **Upload files**
3. Sleep alle bestanden uit deze map erin
4. Klik **Commit changes**

**Optie B — Via Git (terminal):**
```bash
git clone https://github.com/<gebruikersnaam>/<repo-naam>.git
cd <repo-naam>
# Kopieer alle bestanden hierheen
git add .
git commit -m "Eerste versie BudgetPlanner"
git push origin main
```

### Stap 3 — GitHub Pages activeren
1. Ga naar je repository → **Settings** (tandwiel)
2. Scroll naar **Pages** in het linkermenu
3. Onder **Source**: kies **Deploy from a branch**
4. Branch: **main** / **root** → klik **Save**
5. Wacht ~1 minuut, ververs de pagina
6. Je URL verschijnt bovenaan: `https://<gebruikersnaam>.github.io/<repo-naam>/`

---

## 📁 Bestandsstructuur

```
/
├── index.html          ← De volledige app (alles-in-één)
├── README.md           ← Deze instructies
└── .nojekyll           ← Zorgt dat GitHub Pages correct werkt
```

---

## 💾 Gegevensopslag

Alle budgetgegevens worden opgeslagen in **localStorage** van de browser — volledig privé, geen server nodig. Gebruik de **CSV Export** knop om een back-up te maken.

---

## 🛠 Aanpassen

Open `index.html` in een teksteditor (bijv. VS Code) om:
- Standaardbedragen te wijzigen (zoek op `DEF = {`)
- Kleuren aan te passen (zoek op `--a:`)
- Categorieën toe te voegen aan de standaarddata

---

*Gemaakt door **Aiman Mahgoub** · 2026*
