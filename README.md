# Personal website

A static HTML/CSS site for Harald Schäfer. No dependencies or build step.

## Pages

- `/` — the blog list, shown as the homepage.
- `/blogs/` — original writing and six articles credited to Harald Schäfer on the comma.ai blog.
- `/projects/` — four personal repositories plus openpilot, miniray, and laika from comma.ai.
- `/pods-talks/` — the TWiST interview and three talks from comma’s official YouTube channel.

The header, type, and colors are shared through `styles.css`.

## Preview

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://localhost:8000. The existing `CNAME` keeps `www.haraschax.com` configured. `.nojekyll` allows GitHub Pages to serve the files directly.

## Blog archive

“Sample efficiency, credit assignment, and self-improvement” is original writing supplied by Harald, dated May 10, 2026.

The comma.ai articles were captured from the live comma.ai site on October 9, 2026. The published sitemap contained 98 posts; seven have an explicit Harald author credit or signature. Team-authored posts and posts that only mention Harald were not attributed to him.

Each archived article retains its complete body, publication date, byline, code, tables, figures, image alternatives, and local videos. Canonical links point to the original articles; comma logos beside the blog titles link to comma.ai. Inline links between archived articles point to the local copies. Other references keep their original destinations.

`assets/comma/` contains all 67 image and video files referenced by the archived bodies (about 68 MB). The embedded tweet in “Autonomy” is preserved as a static quotation and original link. Slack excerpts retain the published card styles and responsive sizing, with Lato fonts and their license stored locally in `assets/fonts/`. Third-party widgets, comments, tracking scripts, and external font requests are not part of the article archive.

`content/blogs.json` records source URLs, dates, asset references, and source/body checksums. `content/assets.json` records each downloaded asset’s source URL, size, and SHA-256 checksum. These files are provenance records; the site does not fetch them or depend on JavaScript to render.

## Projects

`content/projects.json` records the repository metadata and star counts fetched from GitHub on October 9, 2026. Repositories are ranked by stars; ties are alphabetical. Descriptions are based on repository READMEs or source files. This is a static snapshot, not a live counter. Owner avatars are stored locally in `assets/github/` and shown beside each project name.

## Pods/Talks

`content/pods-talks.json` records the official video URLs, channel names, publication dates, and durations verified from YouTube. The page links directly to the recordings.

To add content, edit the corresponding HTML index and create an article directory containing `index.html`. Update the provenance records when replacing archived content or refreshing repository metadata.
