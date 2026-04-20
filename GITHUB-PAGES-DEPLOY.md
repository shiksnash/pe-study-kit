# GitHub Pages Deployment (Finance Projects / PE Study Kit)

This project is ready for GitHub Pages with `index.html`.

## 1) Open terminal in this folder

```bash
cd "/Users/shikharnashine/Desktop/Finance Projects/PE Study Kit"
```

## 2) Initialize git and commit

```bash
git init
git add .
git commit -m "Initialize PE Study Kit web app"
```

## 3) Create GitHub repository and push

### Option A: with GitHub CLI (`gh`)

```bash
gh repo create pe-study-kit --public --source=. --remote=origin --push
```

### Option B: via GitHub website

1. Create new public repo (example: `pe-study-kit`)
2. Then run:

```bash
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/pe-study-kit.git
git push -u origin main
```

## 4) Turn on GitHub Pages

In GitHub repo:

1. Go to **Settings**
2. Go to **Pages**
3. Under **Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/(root)**
4. Save

Your URL will be:

`https://<YOUR_USERNAME>.github.io/pe-study-kit/`

## 5) Use on iPhone + Mac

- Open that URL on both devices
- On iPhone Safari: Share -> Add to Home Screen

## Notes

- `index.html` is the live app entry point for Pages.
- `pe-study-kit.html` is the same app file kept explicitly for local usage.
- LLM API keys are stored in browser local storage per device.
