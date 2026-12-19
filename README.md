# Robotics & AI Brief

Archive repository for **Robotics & AI Brief** — a twice-weekly magazine (HTML & PDF) and ~10-minute audio briefing (*Wirabot's Automated Bi-weekly AI and Robotics Update*) covering global robotics, frontier AI, and Malaysian robotics & AI updates.

- **Live site:** https://wirabotsdnbhd.github.io/wirabot-automated-news/
- **Schedule:** Mondays & Thursdays, 08:00 MYT (UTC+8)
- **Retention:** Rolling 5-month archive (older editions are pruned automatically)

## Repository Layout

```text
.
├── .nojekyll                      # Serves static files directly on GitHub Pages
├── index.html                     # Generated archive page with inline podcast player
└── issues/
    └── YYYY-MM-DD/
        ├── index.html             # Self-contained edition HTML
        ├── robotics_ai_newsletter_YYYY-MM-DD.pdf
        ├── robotics_ai_podcast_YYYY-MM-DD.mp3   # Present when audio generation succeeds
        └── meta.json              # Edition metadata used to build index.html
```

## Notes

- All files in this repository are generated and pushed automatically by the publishing pipeline. Manual edits to `index.html` or `issues/` will be overwritten on the next run.
- Editions strictly older than 5 calendar months are deleted automatically and the branch history is squashed on prune to keep the repository within GitHub Pages size limits.
- Every edition cites public web sources only.
