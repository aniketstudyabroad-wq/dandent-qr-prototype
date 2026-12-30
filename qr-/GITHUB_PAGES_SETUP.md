# How to Host QR Scanner on GitHub Pages

## Option 1: Using GitHub Desktop (Easiest - No Command Line)

1. **Download GitHub Desktop** (if you don't have it)
   - Go to https://desktop.github.com/
   - Download and install GitHub Desktop

2. **Create a GitHub Account** (if you don't have one)
   - Go to https://github.com/ and sign up

3. **Create a New Repository**
   - Open GitHub Desktop
   - Click "File" → "New Repository"
   - Name: `qr-scanner` (or any name you prefer)
   - Local Path: Choose your project folder `F:\KTH\Study-Material\P1 Y2\ML2308\Prototype\qr-`
   - Description: "Production QR Station - QR Code Scanner"
   - Leave "Initialize this repository with a README" unchecked
   - Click "Create Repository"

4. **Publish to GitHub**
   - In GitHub Desktop, click "Publish repository"
   - Make sure "Keep this code private" is unchecked (public repos are free for GitHub Pages)
   - Click "Publish Repository"

5. **Enable GitHub Pages**
   - Go to your repository on GitHub.com
   - Click "Settings" tab
   - Scroll down to "Pages" in the left sidebar
   - Under "Source", select "Deploy from a branch"
   - Branch: `main` (or `master`), folder: `/ (root)`
   - Click "Save"

6. **Access Your Site**
   - Wait 1-2 minutes for GitHub to build
   - Your site will be at: `https://YOUR_USERNAME.github.io/qr-scanner/`
   - Replace `YOUR_USERNAME` with your GitHub username

---

## Option 2: Using Command Line (If you have Git installed)

### Step 1: Initialize Git Repository (if not already done)

```bash
cd "F:\KTH\Study-Material\P1 Y2\ML2308\Prototype\qr-"
git init
git add index.html
git commit -m "Initial commit: QR Scanner application"
```

### Step 2: Create Repository on GitHub

1. Go to https://github.com/new
2. Repository name: `qr-scanner` (or any name)
3. Choose Public (required for free GitHub Pages)
4. **Do NOT** check "Initialize with README"
5. Click "Create repository"

### Step 3: Connect and Push to GitHub

GitHub will show you commands - use these:

```bash
git remote add origin https://github.com/YOUR_USERNAME/qr-scanner.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

### Step 4: Enable GitHub Pages

1. Go to your repository on GitHub: `https://github.com/YOUR_USERNAME/qr-scanner`
2. Click "Settings" tab
3. Scroll to "Pages" in left sidebar
4. Source: "Deploy from a branch"
5. Branch: `main`, folder: `/ (root)`
6. Click "Save"

### Step 5: Access Your Site

Your site will be live at:
`https://YOUR_USERNAME.github.io/qr-scanner/`

---

## Option 3: Direct Upload via GitHub Web Interface

1. Go to https://github.com/new
2. Create a new repository (public)
3. After creating, click "uploading an existing file"
4. Drag and drop your `index.html` file
5. Click "Commit changes"
6. Go to Settings → Pages
7. Select "Deploy from a branch" → `main` → `/ (root)`
8. Save

---

## Important Notes

### HTTPS Required
- GitHub Pages serves over HTTPS, which is required for camera access
- Your QR scanner will work properly once hosted on GitHub Pages

### Updating Your Site
- Make changes to `index.html` locally
- Commit and push changes:
  ```bash
  git add index.html
  git commit -m "Description of changes"
  git push
  ```
- GitHub Pages will automatically rebuild (takes 1-2 minutes)

### Custom Domain (Optional)
- You can use a custom domain in Settings → Pages
- Or keep the free `username.github.io` URL

### Troubleshooting
- If site doesn't load: Wait 2-3 minutes after enabling Pages
- Clear browser cache if you see old version
- Check Settings → Pages to confirm deployment status



