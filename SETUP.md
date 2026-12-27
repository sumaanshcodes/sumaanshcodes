# GitHub Profile Deployment Guide (`sumaanshcodes`)

This package contains everything needed to publish your custom GitHub profile README for **`sumaanshcodes`**.

---

## Project Structure

```text
sumaanshcodes-profile/
├── README.md
├── SETUP.md
├── CONTENTS.txt
├── assets/
│   ├── doomsday-hero.svg              # Animated hero banner with embedded portrait (1200×320)
│   ├── doomsday-architecture.svg      # Animated backend systems matrix (1200×560)
│   ├── doomsday-profile-card.svg      # Animated profile showcase card (1200×320)
│   ├── doomsday-projects.svg          # 3-column featured project dossiers (1200×330)
│   ├── doomsday-section-about.svg     # Section header bar — About Me
│   ├── doomsday-section-stack.svg     # Section header bar — Tech Arsenal
│   ├── doomsday-section-projects.svg  # Section header bar — Featured Missions
│   ├── doomsday-section-stats.svg     # Section header bar — Telemetry & Streak
│   ├── doomsday-section-connect.svg   # Section header bar — Connect & Channels
│   ├── doomsday-footer.svg            # Animated plasma wave footer (1200×106)
│   └── avatar.jpg                     # Extracted portrait source
└── .github/
    └── workflows/
        └── snake.yml                  # Automated daily contribution snake workflow
```

---

## Step 1: Create the Special Profile Repository

1. Sign in to GitHub as **`sumaanshcodes`**.
2. Click **New repository** (`+` icon → **New repository**).
3. Name the repository **exactly**: `sumaanshcodes` (matching your username).
4. Set visibility to **Public** — **required** so GitHub displays the README on your profile page.
5. Leave initialization options blank (or initialize with a README and overwrite it in Step 2).
6. Click **Create repository**.

---

## Step 2: Upload All Files to the Repository Root

Extract the ZIP archive and upload the **contents inside** the folder directly to the **root** of the `sumaanshcodes` repository (do **not** wrap them inside a subfolder like `sumaanshcodes-profile/`).

Make sure these paths exist at the root of the `main` branch:

- `README.md`
- `SETUP.md`
- `assets/hero-banner.png` (plus the `.svg` sources and other images)
- `.github/workflows/snake.yml`

### Option A — Upload via GitHub Web UI
1. In your `sumaanshcodes` repo, click **Add file → Upload files**.
2. Drag and drop `README.md`, `SETUP.md`, `assets/`, and `.github/` together.
   > **Note:** On some browsers/OS file pickers, hidden folders like `.github/` may be skipped when uploading via drag-and-drop. If `.github/workflows/snake.yml` does not appear, click **Add file → Create new file**, name it `.github/workflows/snake.yml`, paste its contents, and commit.
3. Click **Commit changes** to the `main` branch.

### Option B — Push via Git CLI (Recommended)
```bash
git clone https://github.com/sumaanshcodes/sumaanshcodes.git
cd sumaanshcodes
# Copy the extracted contents (README.md, SETUP.md, assets/, .github/) into this folder
git add .
git commit -m "Add custom GitHub profile README, graphics, and snake workflow"
git push origin main
```

---

## Step 3: Configure GitHub Actions Permissions

1. Open your `sumaanshcodes` repository on GitHub.
2. Go to **Settings → Actions → General**.
3. Scroll to **Workflow permissions**.
4. Select **Read and write permissions**.
5. Click **Save**.

> The workflow uses GitHub's built-in `GITHUB_TOKEN` automatically. You do **not** need to create a personal access token.

---

## Step 4: Run the Contribution Snake Workflow

1. Click the **Actions** tab in your `sumaanshcodes` repository.
2. Select **Generate GitHub Contribution Snake** in the left sidebar.
3. Click **Run workflow** → choose branch `main` → click **Run workflow**.
4. Wait for the job to finish with a green checkmark.
5. Confirm that a new branch named **`output`** has been created containing:
   - `github-contribution-grid-snake.svg`
   - `github-contribution-grid-snake-dark.svg`
6. Refresh your GitHub profile page (`https://github.com/sumaanshcodes`). The snake animation will now render and automatically refresh daily at `00:17 UTC`.

---

## Troubleshooting

### Contribution snake shows a broken image
- **The `output` branch does not exist yet:** Run **Generate GitHub Contribution Snake** manually once from the **Actions** tab.
- **Permission denied / 403 error while pushing to `output`:** Open **Settings → Actions → General → Workflow permissions**, enable **Read and write permissions**, save, and re-run the workflow.
- **Workflow file missing:** Verify the exact path is `.github/workflows/snake.yml` (note the leading dot in `.github` and the exact spelling of `workflows`).
- **Cached image on GitHub:** GitHub's image proxy (`camo`) caches raw images. Wait a few minutes or hard-refresh (`Ctrl+Shift+R`).
- **Repo is private:** The `raw.githubusercontent.com/sumaanshcodes/sumaanshcodes/output/...` URLs only load publicly when the `sumaanshcodes` repository is **Public**.
- **Branch name mismatch:** The workflow triggers on pushes to `main`. If your default branch is named `master`, update `branches: [main]` in `.github/workflows/snake.yml` to `master`.

### Dynamic stats cards (`github-readme-stats`, `activity-graph`, `streak-stats`) fail to load
- These cards rely on free public Vercel/Demolab endpoints that may occasionally experience rate limits or cold starts. Refreshing the page usually resolves temporary outages.
- Make sure your GitHub profile and repositories are public so contribution counts and language stats can be queried.
- Note: Private contributions are only counted on GitHub's graph if you enable **Private contributions** under your GitHub profile contribution settings.

### Local images (`assets/*.png`) do not load
- Confirm the `assets/` folder is at the root of the repository (same level as `README.md`).
- File names are **case-sensitive** on GitHub. Keep exact lowercase filenames:
  - `assets/hero-banner.png`
  - `assets/profile-card.png`
  - `assets/backend-architecture.png`

### Profile avatar does not load
- The top profile image loads directly from `https://www.sumaanshcodes.xyz/sumansh-avatar.png`.
- Confirm that URL returns HTTP 200 in your browser. If the domain ever changes, update the `src` attribute in line 4 of `README.md`.

### Re-exporting PNGs after editing SVGs
- The `.svg` files in `assets/` are your editable vector sources.
- `profile-card.svg` embeds your real avatar directly as a base64 JPEG so it stays sharp offline and without external requests.
- After editing any `.svg`, re-export it at `1800×480` (for `hero-banner.png` and `profile-card.png`) or `1800×840` (for `backend-architecture.png`) and commit both files.

---

## Checklist Before Publishing

- [ ] Repository name is exactly `sumaanshcodes` and visibility is **Public**.
- [ ] `README.md`, `SETUP.md`, `assets/`, and `.github/workflows/snake.yml` are at the repository root.
- [ ] **Read and write permissions** enabled in **Settings → Actions → General**.
- [ ] Contribution Snake workflow executed once and `output` branch populated.
- [ ] Links verified: Portfolio, LinkedIn, LeetCode, Email, SRPS Live Demo, CoachCode.ai repo, and MediStock repo.
