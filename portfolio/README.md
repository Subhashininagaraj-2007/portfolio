# Subhashini N — Personal Portfolio

A modern dark-themed portfolio website. **Works 100% offline — no internet needed.**

---

## 🚀 How to Run Locally

### Simplest — just double-click
Double-click `index.html` → opens in your browser instantly. Done!

### VS Code Live Server (recommended for development)
1. Open the `portfolio` folder in VS Code
2. Install the **Live Server** extension (by Ritwick Dey)
3. Right-click `index.html` → **Open with Live Server**
4. Opens at `http://127.0.0.1:5500`

### Python (if installed)
```bash
cd portfolio
python -m http.server 3000
```
Then visit `http://localhost:3000`

---

## 📁 File Structure

```
portfolio/
├── index.html     ← Everything lives here (HTML + CSS + JS, self-contained)
├── css/
│   └── style.css  ← Reference copy of styles (for editing hints)
├── js/
│   └── main.js    ← Reference copy of JS (for editing hints)
└── README.md
```

> **Note:** All CSS and JS are embedded inside `index.html` so it works offline
> without needing a server or internet connection.

---

## ✏️ How to Customise

Open `index.html` in any text editor (VS Code, Notepad, etc.)

| What               | Where in index.html                          |
|--------------------|----------------------------------------------|
| Name / bio         | `<!-- HERO -->` and `<!-- ABOUT -->` sections |
| Projects           | `<!-- PROJECTS -->` section                  |
| Skills             | `<!-- SKILLS -->` section                    |
| Certifications     | `<!-- CERTIFICATIONS -->` section            |
| Contact links      | `<!-- CONTACT -->` section                   |
| Accent colour      | `:root { --accent: #a78bfa; }` in `<style>`  |
| Background colour  | `:root { --bg: #0a0a0f; }` in `<style>`      |

---

## 🌐 Deploy Online (Free)

**Netlify Drop** (easiest — 30 seconds):
1. Go to https://app.netlify.com/drop
2. Drag the `portfolio` folder onto the page → live instantly!

**GitHub Pages:**
1. Push folder to a GitHub repo
2. Settings → Pages → Source: main branch
3. Live at `https://yourusername.github.io/repo-name`

---

## 📬 Contact
- Email: subhashini7053@gmail.com
- GitHub: github.com/Subhashininagaraj-2007
- LinkedIn: linkedin.com/in/subhashini-nagaraj-6991a233b
