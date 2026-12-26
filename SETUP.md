# Setup: R4hul2002 Profile README

## 1. Repository structure

The profile README lives in a public repository named exactly like your username.

```
R4hul2002/                      <- repo name must equal username
├── README.md                   <- the profile page
├── .github/
│   └── workflows/
│       └── snake.yml           <- builds the contribution snake
└── assets/
    ├── hero.svg                <- animated hero banner (committed)
    ├── footer.svg              <- animated waveform footer (committed)
    └── diagrams/
        ├── memory-subsystem.svg
        ├── riscv-toolchain.svg
        ├── fpga-bridge.svg
        └── ethernet-mac.svg    <- architecture thumbnails (you supply these)
```

The `snake.svg` files are not committed by hand. The workflow generates them and pushes them to a branch named `output`, which the README reads from.

## 2. Placeholders to replace before publishing

| Placeholder | Where | Replace with |
|---|---|---|
| `YOUR_EMAIL` | README badges | your public contact email |
| `YOUR_LINKEDIN` | README badges | your LinkedIn handle |
| `REPO-NAME` (x4) | Selected Projects | real repository name for each project |
| Architecture thumbnails | `assets/diagrams/` | rendered diagrams of each design (PNG or SVG) |

Remove any project card you cannot back with a real repository. The brief asks for evidence-based claims only.

## 3. Publish

1. Create the repo `R4hul2002/R4hul2002` on GitHub, public, with a README.
2. Copy the contents of this folder into it, keeping the paths above.
3. Commit and push to `main`.
4. Open the **Actions** tab, select **Contribution snake**, and click **Run workflow** once. It creates the `output` branch.
5. Check the profile page. The snake image appears after the first run.
6. Under **Settings → Actions → General**, make sure workflow permissions allow read and write for `GITHUB_TOKEN`. The workflow also requests `contents: write` explicitly.

## 4. Verify before relying on it

- Paste the README into the GitHub editor preview, or push a draft, and check every image loads.
- Badge and typing-animation URLs are rendered by third-party services. Check them in a private browser window, since some are cached.
- SVG animations (`hero.svg`, `footer.svg`) run when GitHub serves them as images. GitHub strips `<script>` and `<style>` from SVGs, so the animations use only SMIL `<animate>` elements. Do not add CSS or JavaScript.

## 5. Fallbacks if a service goes down

| Feature | Primary | Fallback |
|---|---|---|
| Typing animation | readme-typing-svg | Replace the `<img>` with a static line: `<h3 align="center">RTL Design Engineer · FPGA Developer · RISC-V Enthusiast</h3>` |
| GitHub stats and top languages | github-readme-stats (Vercel) | Self-host the same project on your own Vercel account, or delete the two images. The snake still works. |
| Contribution snake | Platane/snk via the `output` branch | If the workflow fails, remove the image. The stats cards remain. |
| Hero and footer | Local SVG in `assets/` | Already self-hosted; no third-party dependency. |
| Badges | shields.io | Replace with plain text in a `<p align="center">` line. |

The Vercel-hosted stats cards are the most likely to fail or rate-limit. Self-hosting is the durable fix.

## 6. Customising the hero

Edit `assets/hero.svg`. The name is a `<text>` element at `y="150"`. Colors use the brief's palette: `#0D1117` background, `#58A6FF` accent, `#00D9FF` secondary, `#E6EDF3` text, `#8B949E` muted. Dash speed is set by each path's `dur` value, and node pulse by each `<animate>` on the circles.
