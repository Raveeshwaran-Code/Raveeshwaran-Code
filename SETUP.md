# SETUP — Raveeshwaran GitHub Profile V6.0

This is a **profile README**: a special repository named exactly the same as
your GitHub username. GitHub shows its `README.md` at the top of your
profile page (github.com/Raveeshwaran-Code). It is not a redesign of GitHub's
own page chrome (the black top bar, the Repositories/Projects/Packages tabs,
the Stars/Followers counters) — those belong to GitHub itself and no README
can change them. See **"About the reference image"** below for exactly what
this project can and can't reproduce.

## 1. Create or open the profile repository

1. On GitHub, create a new **public** repository named **exactly**
   `Raveeshwaran-Code` (same as your username, case-sensitive).
   If it already exists, just open it.
2. GitHub will show a banner offering to add a README — you can ignore that;
   you're uploading your own.

## 2. Upload these files

1. Download and unzip `Raveeshwaran-GitHub-Profile.zip`.
2. In your repository, click **Add file → Upload files**.
3. Drag in **everything**, keeping the folder structure intact:
   - `README.md`
   - `SETUP.md`, `VERSION.txt` (optional, but useful for your own records)
   - the whole `assets/` folder
   - the whole `.github/` folder (this is what holds the workflow files —
     GitHub only recognizes workflows at exactly `.github/workflows/*.yml`)
4. Commit directly to the **`main`** branch. (If your default branch is
   called `master` instead, see **Troubleshooting → "Images don't show up"**
   below — you'll need to update the branch name in the image URLs.)

## 3. Turn on the automatic contribution graphics

The repository ships with two workflows already wired up:

| Workflow file | What it does | Where it publishes to |
|---|---|---|
| `.github/workflows/github-snake.yml` | Renders the animated "snake" that eats your real contribution squares | a branch called **`output`** (created automatically) |
| `.github/workflows/contribution-3d.yml` | Renders a 3D view of your real contribution calendar | `profile-3d-contrib/` folder on **`main`** (created automatically) |

To run them the first time:

1. Go to the **Actions** tab of your repository.
2. If prompted, click **"I understand my workflows, go ahead and enable
   them"**.
3. Open **"Generate Contribution Snake"** → **Run workflow** → **Run
   workflow**. Wait for it to finish (green check).
4. Open **"Generate 3D Contribution Graph"** → **Run workflow** → **Run
   workflow**. Wait for it to finish (green check).
5. Refresh your profile page — the contribution graphics in the README will
   now load for real, using your actual commit history. They will also
   re-run automatically once a day after this.

Both workflows use only the built-in `GITHUB_TOKEN` that GitHub provides
automatically to every repository — you do not need to create or paste in
any personal access token or secret.

## 4. Filling in real projects

Section 6 of your brief was explicit: **no invented projects, stats, or
ratings.** This session could not reach a live listing of your repositories
at `github.com/Raveeshwaran-Code` to pull real names and descriptions
automatically, so `README.md` currently ships with a clearly-labeled
placeholder in the **PROJECT SHOWCASE** section instead of guessed data.

To replace it with real project cards, send me (or paste into this chat)
for each repository you want featured:

- the exact repository name
- a one-line real description (or I can pull it from the repo if it's
  public and you give me the link again in a later message)
- the primary language
- the repo URL

I'll then build a matching cinematic project-card block, styled consistently
with the rest of this README, and you replace the placeholder section with
it. If you'd rather do it yourself, copy this pattern per project:

```html
<table>
<tr>
<td width="50%">

### 🔹 Project Name
Real one-line description of what it does.

**Language:** Python &nbsp;•&nbsp; [View Repository ↗](https://github.com/Raveeshwaran-Code/REPO-NAME)

</td>
</tr>
</table>
```

## 5. About the reference image

The reference dashboard image you shared shows GitHub's **own page
chrome** — the top navigation bar, the Repositories/Projects/Packages tabs,
and the Stars/Followers counters in the sidebar. Those are rendered by
GitHub itself from your account data; a README cannot redraw or restyle
them, on any plan, for any user. What a README *can* control is everything
below that chrome — which is exactly what this project rebuilds in the same
palette, lighting and layout language as the reference (metallic hero
title, cinematic blue lighting, HUD-style panels, animated terminal,
contribution visuals, premium contact panel).

If you want the literal full-page look from the reference image — including
custom navigation and a styled sidebar — that's only possible on a real
website, which is exactly why your brief's own Section 10 says that effect
belongs on your **portfolio site** (`raveeshwaran-code.github.io`), not the
README. I'm happy to build that portfolio version separately if you want it.

## Troubleshooting

**Images don't show up after uploading.**
The README references images with URLs like:
`https://raw.githubusercontent.com/Raveeshwaran-Code/Raveeshwaran-Code/main/assets/hero.svg`
This only works if:
- the repository name is exactly `Raveeshwaran-Code` (case-sensitive),
- the files are really at `assets/...` in that repo, and
- your default branch is really called `main`.

If your default branch is `master` (or anything else), open `README.md` and
replace `/main/` with your branch name in every `raw.githubusercontent.com`
URL (find-and-replace works fine for this).

**The contribution snake / 3D graph look broken or missing.**
These two images do not exist until their workflow has run at least once —
see step 3 above. Until then, GitHub will show a broken-image icon for just
those two images; everything else in the README is unaffected because every
other asset is already committed as a static file in `assets/`.

**A workflow run fails with a permissions error.**
Go to **Settings → Actions → General → Workflow permissions** in your
repository and make sure **"Read and write permissions"** is selected, then
re-run the workflow from the Actions tab.

**The animated SVGs don't appear to animate.**
Some mobile browsers and some RSS/email readers pause SVG animation to save
battery. On github.com in a desktop or mobile browser they animate
normally; a static screenshot is simply a snapshot of one animation frame.

**I renamed a file in `assets/` and now it's broken.**
GitHub's raw URLs are case-sensitive. If you rename `Hero.svg` to `hero.svg`
(or vice versa), update every reference to that file in `README.md` to
match exactly.

## Responsive behavior

Every image in this README is a full-width SVG (`width="100%"`), so it
scales down cleanly on tablet and mobile without horizontal scrolling or
cut-off edges — GitHub's own markdown renderer handles the scaling. Text
inside each SVG uses generous font sizes designed to stay legible when the
whole graphic shrinks to a phone-width column.
