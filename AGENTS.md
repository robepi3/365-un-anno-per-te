# 365 – Un anno per te: project boundaries
- This repository is exclusively for the 365 personal growth app. Its canonical existing GitHub Pages path is `/365-un-anno-per-te/`.
- Do not use ROBE FIT code, visuals, links, app identifiers, or storage. Never modify the separate `robepi3/robefit` repository while working on a 365-only request.
- Preserve the existing manifest identity/start URL and the localStorage keys `365-un-anno-per-te-v1`, its mirror and badge preference unless the owner explicitly approves a data migration with backup.
- Service worker requests must be limited to this app's own directory, and cache operations to its own `365-cache-` namespace. Never clear all origin caches or storage.
- Preserve the approved 365 icon in the favicon, Apple touch icon and manifest; do not copy ROBE FIT assets.
- Keep deployment and commits within this repository. A different hostname requires a planned backup/restore and explicit owner approval.
