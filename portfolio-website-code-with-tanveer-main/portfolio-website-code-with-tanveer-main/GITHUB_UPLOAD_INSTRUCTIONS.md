# How to Upload Portfolio to GitHub

## Method 1: Using Git Commands (Terminal)

### Step 1: Navigate to your project folder
```powershell
cd "C:\Users\User\Downloads\portfolio-website-code-with-tanveer-main\portfolio-website-code-with-tanveer-main"
```

### Step 2: Initialize Git repository
```powershell
git init
```

### Step 3: Add all files
```powershell
git add .
```

### Step 4: Create your first commit
```powershell
git commit -m "Initial commit: Portfolio website"
```

### Step 5: Create a new repository on GitHub
1. Go to https://github.com/new
2. Name your repository (e.g., "portfolio-website" or "my-portfolio")
3. **DO NOT** initialize with README, .gitignore, or license
4. Click "Create repository"

### Step 6: Connect to GitHub and push
```powershell
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

**Replace:**
- `YOUR_USERNAME` with your GitHub username
- `YOUR_REPO_NAME` with your repository name

---

## Method 2: Using GitHub Desktop (Easier)

1. Download GitHub Desktop: https://desktop.github.com/
2. Sign in with your GitHub account
3. Click "File" → "Add Local Repository"
4. Browse to your project folder
5. Click "Publish repository"
6. Choose repository name and description
7. Click "Publish Repository"

---

## Enable GitHub Pages (To Host Your Website for Free)

After uploading:

1. Go to your repository on GitHub
2. Click "Settings" tab
3. Scroll to "Pages" in the left sidebar
4. Under "Source", select "Deploy from a branch"
5. Choose "main" branch and "/ (root)" folder
6. Click "Save"
7. Your website will be live at: `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`

---

## Important Notes

✅ **Files included:**
- All HTML, CSS, JavaScript files
- All images and assets
- PDF resume (final cv.pdf)
- README.md

✅ **Files excluded (via .gitignore):**
- System files (.DS_Store, Thumbs.db)
- Editor files (.vscode, .idea)
- Temporary files

---

## Quick Commands Reference

```powershell
# Check status
git status

# See what files will be uploaded
git add .
git commit -m "Your commit message"
git push
```

