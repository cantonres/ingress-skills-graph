# Ingress Skills Graph

> Import your agent data to generate a six-axis skill ring — or define your own. Export high-resolution images for memes or your Biocard.

[中文](README.md) · [English](#quick-start)

**Use it online:** https://cantonres.com/ingress-skills-graph/

## Screenshots

The web interface (dark theme, Resistance colours):

![Web interface](docs/screenshots/overview.png)

High-resolution transparent exports:

| Resistance | Enlightened |
| --- | --- |
| ![Resistance example](docs/screenshots/resistance-1800.png) | ![Enlightened example](docs/screenshots/enlightened-1800.png) |

## What you can do

- **Paste your data**: take your profile stats from the Ingress app (copy or export — the entry point varies by version; header + values, or one `field value` per line) and paste them into the box. The six most prominent metrics are picked automatically and drawn on a single-person relative scale.
- **Define your own**: skip real data and enter six skills with your own names and values.
- **Two faction palettes**: Resistance blue / Enlightened green, switched in one click along with the emblem and legend.
- **Light and dark themes**: a dark terminal look or a light battle-map look.
- **Fine-tune the style**: line widths, fill, emblem, fonts, vertex values and more — setups can be saved.
- **High-resolution export**: transparent PNG at 2× / 3× / 4×, up to 3600×3600 pixels.

## Quick start

Open the online URL — no install, no account: https://cantonres.com/ingress-skills-graph/

1. On the **Ingress data** tab, paste profile data taken from the Ingress app (copied or exported) and click **Parse data**; or switch to **Custom skills** and fill in six skills directly.
2. Optionally click **Auto-pick**, or adjust each axis's field, value and baseline by hand.
3. The preview updates live. Pick a faction, theme and style, then click **Export transparent PNG**.
4. The language button (EN / 中) is reflected in the URL as `#en`, so you can share the English version directly.

## Where the data comes from

Open your own agent profile in the Ingress app, switch the time span to **ALL TIME**, and use the app's copy or export function to get the stats out (depending on the version this may be a copy button or an export/share action). Then paste the resulting text into this page. JSON objects and one `field value` per line are also accepted. Field names ignore case, spaces and brackets, so `Lifetime AP` equals `lifetime_ap`.

The reference baselines come from elsewhere: global distributions from [Agent-stats global](https://agent-stats.com/global.php), and medal tiers from the [Agent-stats FAQ](https://agent-stats.com/faq).

## Privacy

All parsing and drawing happens locally in your browser — **nothing is uploaded to any server**. Saved setups live only in your browser's localStorage.

## Related projects

- [Mission Atlas](https://github.com/cantonres/ingress-banner-atlas) — A local-deployment tool for filtering and sorting puzzle missions.
- [GDPR Data Visualizer](https://github.com/cantonres/ingress-gdpr-personal-data-visualizer) — Turn your own Ingress data export into maps, heatmaps and dashboards, parsed locally.
- [Ingress Cards](https://cantonres.com/canton-ingress-cards/) — Archive and display physical Ingress cards digitally.

## Development log

Newest first, listing user-facing changes.

| Date | Change |
| --- | --- |
| 2026-11-24 | Added a related-projects section to the disclaimer popover; language is now reflected in the URL hash so the English version can be shared directly; project icons use each project's favicon; added the MIT licence and user-facing READMEs. |
| 2026-11-24 | Split the save state into data (Ingress / custom) and style-only, so saving one no longer marks the other as saved. |
| 2026-11-23 | Adopted the Ingress tactical-terminal look: real faction emblems, an agent status strip, a scope-frame preview, light/dark themes, larger type and mobile touch-target adjustments. |
| 2026-11-23 | Added a GitHub link and disclaimer popover to the top bar, moved footer notes and the changelog into it, and added the hexagonal favicon. |
| 2026-11-21 | Launched: paste profile data taken from the Ingress app or define six custom skills to draw a skill ring, with transparent PNG export at 2× / 3× / 4×; then added EN/中文 switching, light/dark themes, faction colours and the style DIY panel. |
| 2026-11-21 | Named setups can be saved in the browser and grouped into Ingress / custom / style-only; an emblem can be overlaid inside the hexagon with size, opacity and colour controls. |

## Disclaimer

An unofficial fan-made tool, not affiliated with Niantic or Ingress. Ingress is a registered trademark of Niantic. Logos belong to their respective owners.
