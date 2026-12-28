# Cookups Analytics — Homemade Food Price Tracker

Dish catalog, kitchen analytics, and price history tracking system for Cookups Bangladesh.

---

<!-- launch -->
## 🎬 Launch film

<p align="center">
  <a href="https://ranehal.github.io/COOKup-analytics/launch.mp4"><img src=".github/media/launch.gif" width="100%" alt="COOKup Tracker launch film, silent preview. Select it to open the full film with sound."></a>
</p>

<p align="center">
  <b><a href="https://ranehal.github.io/COOKup-analytics/">Open the live dashboard</a></b> ·
  <a href="https://ranehal.github.io/COOKup-analytics/launch.mp4">Watch the full film with sound</a> (1080p, 21 s) ·
  <a href=".github/media/SPEC.md">Read the film spec</a>
</p>

An enamel tiffin carrier opens tier by tier. Each tier is one real dish whose price changed.

## 🌐 The dashboard

<table>
  <tr>
    <td width="76%"><a href="https://ranehal.github.io/COOKup-analytics/"><img src=".github/media/launch-desktop.jpg" alt="COOKup Tracker on a desktop screen"></a></td>
    <td width="24%"><a href="https://ranehal.github.io/COOKup-analytics/"><img src=".github/media/launch-phone.jpg" alt="COOKup Tracker on a phone"></a></td>
  </tr>
</table>

Enamel blue and white, like a tiffin carrier. It adapts to desktop, tablet and phone.

In the data behind the film (22 August 2026 to 23 November 2026): **6,924** products, **30** with a price that moved. A price counts as a low only if it has been at least 3% and ৳1 higher before.

> COOKups' photo server did not answer on 28 December 2026, so the dashboard shows drawn plates where photos belong.

---

## 🛠️ Features & Architecture

- **Automated Price Tracking**: Scrapes live catalog prices and logs historical deltas.
- **Fast Interactive UI**: Clean, responsive frontend with search, filters, and movers panels.
- **Automated GitHub Pipeline**: Continuous scraping and daily snapshot deployments via GitHub Actions & Kaggle orchestrator.

## ⚡ Local Run Instructions

```bash
# Run the scraper entry point
python scraper.py

# Serve dashboard locally
python -m http.server 8000
```
