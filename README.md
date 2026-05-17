# GYAN – The University of Skills

**Website:** [https://gyaninstitute-ptk.netlify.app/](https://gyaninstitute-ptk.netlify.app/)

A modern, responsive, and premium static website for **Gyan Institute**, Pathankot's premier hub for academic and professional skill development.

---

## 🗂️ Project Structure

```
gyan_project/
│
├── index.html          ← Home page
├── about.html          ← About / Director's profile
├── courses.html        ← All programs & course offerings
├── facilities.html     ← Campus infrastructure
├── gallery.html        ← Photo gallery
├── contact.html        ← Contact form & map
│
├── style.css           ← All custom CSS (animations, glassmorphism, etc.)
├── script.js           ← All JS (scroll reveal, tilt effect, form validation)
│
├── assets/
│   ├── images/
│   │   ├── logo.png         ← Institute logo (place here)
│   │   └── director.png     ← Director photo (place here)
│   ├── icons/               ← Custom icons (if any)
│   └── fonts/               ← Self-hosted fonts (if any)
│
├── _redirects          ← Cloudflare Pages / Netlify redirect rules
└── README.md
```

---

## 🚀 Deployment

### Cloudflare Pages
1. Push this folder to a **GitHub repository**
2. Go to [Cloudflare Pages](https://pages.cloudflare.com/) → Create a project
3. Connect your GitHub repo
4. **Build settings:** Leave blank (static site — no build command needed)
5. **Output directory:** `/` (root)
6. Deploy!

### GitHub Pages
1. Push to GitHub → go to **Settings → Pages**
2. Set source to `main` branch, root `/`
3. Your site will be live at `https://<username>.github.io/<repo>/`

---

## ✅ Deployment Compatibility

- ✅ All asset paths are **relative** (no leading `/`)
- ✅ No broken image references (external images use full URLs)
- ✅ No MIME type errors
- ✅ No routing issues
- ✅ Works on GitHub Pages, Cloudflare Pages, Netlify, Vercel

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Structure | HTML5 (Semantic) |
| Styling | Tailwind CSS (CDN) + Custom CSS |
| Fonts | Google Fonts (Manrope) + Material Symbols |
| Scripting | Vanilla JavaScript (ES6+) |
| Hosting | Cloudflare Pages / GitHub Pages |

---

## 📞 Contact

**Gyan Institute**  
Aman Vihar, Patel Chowk, Pathankot, Punjab - 145001  
📞 +91 98780 18003  
💬 [WhatsApp](https://wa.me/919878018003)
