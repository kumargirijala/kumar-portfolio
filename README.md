
# My Portfolio (React)

A clean, minimal portfolio for **Kumar Brahma Teja Girijala** (MCA 2025, Full‑Stack Web Developer).  
No Tailwind — pure CSS for easy setup.

## 🚀 Quick Start
```bash
npm install
npm start
```

## ✏️ Update Your Details
- In `public/index.html` and `src/App.js`, replace email, GitHub, and LinkedIn links.
- In `src/App.js`, update the `projects` array with your real links.
- Replace the profile image URL in the `Hero` section with your own image link.

## 🌐 Deploy to GitHub Pages
1. Edit `package.json` → set your GitHub username:
```json
"homepage": "https://your-username.github.io/my-portfolio"
```
2. Initialize and push to a GitHub repo named `my-portfolio`:
```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/<your-username>/my-portfolio.git
git push -u origin main
```
3. Deploy:
```bash
npm run deploy
```

Your site will be live at:  
`https://your-username.github.io/my-portfolio`

## 📁 Structure
```
my-portfolio/
  public/
    index.html
    favicon.ico
  src/
    App.js
    index.js
    styles.css
  package.json
```

## 🧑‍🎨 Customize Theme
Edit CSS variables at the top of `src/styles.css`:
```css
:root{
  --bg:#0b0f17;
  --card:#111827;
  --brand:#8b5cf6;
  --brand-2:#06b6d4;
}
```

Happy building! 🎯
