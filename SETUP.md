# Launch Guide — `ishaann26/ishaann26` (3D Cloud Edition)

## Step 1: Social links ✅ Already done!
GitHub, LinkedIn, and Gmail are already added in `README.md`.

## Step 2: GitHub par special profile repo banao
1. Open [github.com/new](https://github.com/new)
2. **Repository name:** `ishaann26` (exact match to username)
3. **Public** select karo — README / `.gitignore` add **mat** karna
4. Default branch **`main`** rehne do → **Create repository**

## Step 3: Push karo (PowerShell / Terminal)
```powershell
cd C:\Users\Hp\.gemini\antigravity\scratch\ishaann26-profile
git init -b main
git add .
git commit -m "feat: launch 3D cloud profile README"
git remote add origin https://github.com/ishaann26/ishaann26.git
git push -u origin main
```

## Step 4: Actions ON karo (3D Graph, Snake & Pac-Man auto-update!)
1. Repo → **Settings → Actions → General → Workflow permissions**
2. **Read and write permissions** select karke **Save** dabao
3. **Actions** tab mein jaake ye 3 workflows ek baar manually **Run workflow** karo:
   - **Generate 3D Contribution Graph**
   - **Generate Snake Animation**
   - **Generate Pac-Man Contribution Graph**
4. Uske baad sab automatic schedule par update hote rahenge!

## Step 5: `CLOUD RUNNER 3D` game ko live karo (GitHub Pages)
1. Repo → **Settings → Pages**
2. Source: **Deploy from a branch** → Branch: **`main`** / Folder: **`/ (root)`** → **Save**
3. 1–2 min baad game live: `https://ishaann26.github.io/ishaann26/game/`
