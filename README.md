# Hot & Cool — Restaurant, Bakery & Banquet Hall (Mau & Madhuban)

Static, mobile-responsive website for **Hot & Cool** (100% Pure Vegetarian Restaurant, Bakery, Ice Cream Parlour & Banquet Hall) serving Fatima Chauraha / NH-29 (Mau), Munshipura (Mau), and Madhuban.

## Project Structure
- `index.html` — Complete static single-page site (Tailwind CSS CDN + Lucide Icons + vanilla JS)
- `images/` — 45 optimized JPEG assets (hero, showcase banners, and 42 unique menu item photos)
- `vercel.json` — Vercel static hosting & image cache configuration

## Deploy to GitHub + Vercel
1. Create a new repository on GitHub (e.g., `hot-and-cool-mau`) under the Entropy Studios organization/account.
2. Push all files from this folder (`index.html`, `images/`, `vercel.json`, `README.md`, `.gitignore`) to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Hot & Cool Mau & Madhuban website"
   git branch -M main
   git remote add origin https://github.com/<your-org>/hot-and-cool-mau.git
   git push -u origin main
   ```
3. Import the repository in [Vercel](https://vercel.com/new) (Framework Preset: **Other**, Build Command: empty, Output Directory: `.`) and click **Deploy**.
