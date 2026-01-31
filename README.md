# Calculator

Simple calculator (HTML/CSS/JS) by Sabreena Khan.

## Files
- `index.html` - markup
- `style.css` - styles
- `script.js` - calculator logic

## Run locally
Open `index.html` in your browser (double-click or from PowerShell):

```powershell
Start-Process index.html
```

## Upload to GitHub (recommended commands)

1. Initialize a local git repo and commit:

```bash
git init
git add .
git commit -m "Initial commit"
```

2a. Create remote via GitHub web: create a new repository at https://github.com/new, then copy the remote URL and run:

```bash
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

2b. Or, if you have the GitHub CLI (`gh`) installed and authenticated:

```bash
gh repo create <repo-name> --public --source=. --remote=origin --push
```

## Notes
- The project is a static site — no build step required.
- Replace `<username>` and `<repo>` with your GitHub username and repository name.
