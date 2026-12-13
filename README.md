# contrib-art

Draw a word or a picture on your GitHub contribution graph, and switch it from a small dashboard.

Each lit cell of a design becomes a run of backdated empty commits on this repo's `main`. The newest `keep_recent_weeks` weeks (5, about a month) are never drawn on, so recent real work stays readable. Only one design is ever on the graph: every switch replaces the whole history of `main`. To remove the art, delete this repo on GitHub.

## Designs

A design is `art/<name>.txt`: up to 7 rows (Sunday at the top) and up to 48 columns.

```
# title: Row of hearts
# tags: picture
.22.22.....##.##.
2222222...#######
```

`.` means empty, `1` to `4` are the four greens, and `#` is the darkest. Lines that start with `# ` (a hash and a space) are metadata. Words: `bin/contrib text "HELLO" --name hello` writes one in the 5×7 font (`lib/font5x7.json`).

## Career: one word per year

`art/career.json` gives each calendar year its own word (where I worked or studied that year) and the commits per lit day. `bin/contrib apply career --push` draws every year at once: open a year on the profile (2016 to 2026) to see its word, centred in that year's graph with at least two empty weeks before it. Each year's commit count is about twice that year's busiest real day, so the word is the darkest green without inflating the total more than needed. Names longer than 8 letters don't fit a year, so they are shortened or swapped for the other employer of that year.

## Commands

```
bin/contrib list                     designs, widths, which one is live
bin/contrib fetch                    save your real calendar (uses gh)
bin/contrib preview hearts           see the graph in the terminal first
bin/contrib apply hearts --push      rewrite main with it and force-push
bin/contrib data                     write site/data.js, then open site/index.html
```

`apply` keeps the old `main` as `refs/contrib-backup/<time>`. It snapshots the files on disk (minus ignored ones) into the newest commit, so commit nothing by hand: just edit and apply.

## Dashboard

`site/index.html` shows your real days with the selected design on top, a gallery with search and tag filters, and a drawing mode: type text or paint on the graph. Drafts stay in the browser until you add them to `art/`. Selecting a design gives the exact command, or the workflow link, to switch to it. Run `bin/contrib data` before opening it locally.

## GitHub setup (once)

1. Create the repo and push `main`.
2. Settings → Secrets → Actions: add `CONTRIB_PUSH_TOKEN`, a fine-grained token for this repo with Contents and Workflows set to read and write. The default token cannot push a history that contains the workflow file.
3. Settings → Variables → Actions: add `CONTRIB_AUTHOR_NAME` and `CONTRIB_AUTHOR_EMAIL`. The email must be linked to your GitHub account, or the commits don't count.
4. Settings → Pages → Source: GitHub Actions. On a private repo, Pages needs a paid plan; on your profile, turn on "Private contributions" so the art shows.

Then Actions → Draw art → Run workflow, with a design name. It draws, pushes, and deploys the dashboard. A plain push to `main` only redeploys the dashboard.

## Things to know

- Shades are relative to the busiest day on the whole graph, and a real day under an art cell adds to it. `top_commits` (250) is well above your busiest real day, and `align` is `left` because August and September hold your busiest real weeks; together they keep every `#` cell the brightest green. `bin/contrib preview` shows the shades before you push.
- Your public total grows by the art's commit count (Cat says MEOW is about 24,000).
- The graph is a rolling year, so art drifts left one column a week. Redraw now and then, or uncomment the Monday schedule in the workflow.
- GitHub only counts about the newest 1,000 commits of one push, so `--push` sends the history in batches of `push_batch` (900), oldest first.
- After a force-push, GitHub can take minutes, sometimes hours, to drop the old design's days.
