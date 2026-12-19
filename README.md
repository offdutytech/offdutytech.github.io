# Off Duty Tech: sources site

The page behind "Links in bio": every fact in every video, with its source.
Live at https://offdutytech.github.io (this repo must stay **public** for free GitHub Pages).

No trackers, no outside requests: the Inter font is in `fonts/`, copied from the video code (`offdutytech/public/brand/fonts`).

## Add a video

1. Copy the whole `<section class="video band" id="...">` block in `index.html` and paste it **above** the last one (newest video first).
2. Change the `id` to the video's ID (`002-wifi-passwords`), the number, title and date.
3. One `<li>` per fact: the claim as the video says it, who published it + date, and the link. Same careful wording as the video page ("regulators said", "settled").
4. Add a button for it in the `<nav class="jump">` list at the top.
5. Back up and go live: `git add .` → `git commit -m "NNN-slug sources"` → `git push`. The site updates in about a minute.

The sources themselves come from the video's page in the vault (`Videos/NNN-slug/NNN-slug.md` → Sources). The vault stays the source of truth.
