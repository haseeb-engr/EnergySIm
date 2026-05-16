# Publishing EnergySim to GitHub

This folder is a **GitHub-ready copy** of the EnergySim project. Your working laboratory copy remains in the parent `EnergySim` directory unchanged.

## What is included

- Application source (`src/`, `src-tauri/`)
- Static assets (`public/Images/`)
- Build configuration and scripts
- Documentation under `docs/`
- `README.md`, `LICENSE`, `.gitignore`

## What is excluded (by design)

- `node_modules/` — reinstall with `npm install`
- `dist/` — rebuild with `npm run build:app`
- `src-tauri/target/` — Rust build cache
- Duplicate root-level `Images/` folder (assets are consolidated under `public/Images/`)

## Step 1 — Create a GitHub repository

1. Sign in to [GitHub](https://github.com).
2. Click **New repository**.
3. Name it e.g. `EnergySim`.
4. Choose **Public** or **Private**.
5. Do **not** initialize with a README (this folder already has one).
6. Create the repository and copy its URL, e.g. `https://github.com/YOUR_USERNAME/EnergySim.git`.

## Step 2 — Initialize Git in this folder

Open a terminal in `GitHub-EnergySim` and run:

```bash
cd path/to/EnergySim/GitHub-EnergySim
git init
git add .
git commit -m "Initial commit: EnergySim energy management simulation game"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/EnergySim.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

## Step 3 — Before your first release build

1. Install dependencies: `npm install`
2. Generate app icons (required for production installer):

   ```bash
   node scripts/generate-icons.mjs
   npx @tauri-apps/cli icon src-tauri/icons/icon.png
   ```

3. Build the Windows installer:

   ```bash
   npm run release:win
   ```

4. Optionally attach the `.exe` from `src-tauri/target/release/bundle/nsis/` to a [GitHub Release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository).

## Large files note

Game media (GIFs, videos) are included so the repo runs out of the box. Total size is ~180 MB. If GitHub warns about large files, consider [Git LFS](https://git-lfs.github.com/) for `*.gif` and `*.mp4` under `public/Images/`.

## Keeping the lab copy and GitHub copy in sync

After changes in your main `EnergySim` folder, re-copy or use Git in the lab folder and push from there. This `GitHub-EnergySim` folder is a snapshot prepared for publication; you may delete and regenerate it anytime using the same layout.

## Suggested repository settings

- **Topics:** `energy-simulation`, `tauri`, `react`, `typescript`, `educational-game`, `desktop-app`
- **Description:** Real-time energy management simulation game for industrial production planning (Tauri + React + TypeScript)
- **License:** MIT (see `LICENSE` — update copyright name if needed)
