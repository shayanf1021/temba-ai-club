# TEMBA AI Club website

Live site: **https://temba-ai.vercel.app**

A plain static site — HTML, CSS, and vanilla JS. **No build step, no framework, no
npm install.** Open `index.html` in a browser and it works. That is deliberate: the
site should stay editable by whoever runs the club next, without a toolchain to learn.

---

## The two things you'll actually edit

### 1. Weekly AI news

Edit **`news-source.md`**, then regenerate the data file:

```
node tools/build-news.js
```

New weeks go at the **top** of the file (newest first). The format:

```
**12/7**

1\) OpenAI:
  - [Headline text](https://example.com/link)
  - [Another headline](https://example.com/other)
    - A nested sub-point

2\) Anthropic:
  - [Headline text](https://example.com/link)
```

Notes:
- The `\)` after the number is required — it escapes the markdown list syntax.
- Bullets nest by indentation, to any depth. Two spaces is level one; add
  2–4 more spaces per level.
- `**M/D**` is the week heading. The year is set by `NEWS_YEAR` in
  `tools/build-news.js` — **bump it every January.**
- `news-data.js` is **generated**. Never hand-edit it; your changes will be
  overwritten on the next build.
- The newest week renders expanded with a "Latest" tag; older weeks collapse.

If you paste from Google Docs, watch for two things it does: it auto-links bare
text like "three.js" into dead URLs (`http://three.js/`), and it exports deeper
bullet levels at odd indent widths. Both are easy to spot in the rendered page.

### 2. Meetings, speakers, and resources

Edit **`meetings.js`**. It is commented at the top and is the only file you need
for schedule changes. Each meeting looks like:

```js
{
  date: "2026-12-07",
  topic: "Guest Speaker: Jane Doe",
  time: "5:15–5:50 PM",
  room: "RRH 5.402",
  description: "One-line summary shown on the card.",
  speaker: "Jane Doe",
  bio: ["Paragraph one.", "Paragraph two."],
  resources: [
    { label: "Deck: Session title", url: "https://..." },
  ],
},
```

- `cancelled: true` marks an off-week and makes the "Next Meeting" banner skip it.
- `skipNextBanner: true` is for side events (lunch & learns) that should keep their
  resources listed but not take over the banner.
- Resources appear in the Resources section, newest first — not on meeting cards.

---

## Running it locally

Any static server works. On Windows there's `start.bat`. Otherwise:

```
python3 -m http.server 8000
```

Then open http://localhost:8000. A plain `file://` open mostly works too, but
the Trainings page needs a server to fetch its data.

---

## How it deploys

Vercel watches the `master` branch of this repo. **Push to `master` and it goes
live in roughly one to two minutes.** There is no `vercel.json` and no build
command — Vercel just serves the files.

Pull request *preview* deploys are gated on Vercel project membership, so a PR
from an outside collaborator may show a failed or skipped preview. That does not
affect production; merging to `master` still deploys normally.

## The Trainings page

`trainings.html` / `trainings.js` / `trainings.css` were contributed by
[@zachasnes](https://github.com/zachasnes). Worth knowing: the course list is
fetched **at page load** from a public Google Sheet
(`1LOaHPOWs0XlF7-O4FD4LfL-CphbTyNfAK44r0mAFwh8`), not from this repo. Editing
that sheet changes the live site immediately, with no commit, review, or deploy.
If you take over the site, get edit access to that sheet — or copy the data into
the repo — or that page is outside your control.

---

## Taking this over

1. The repo is public: clone it, or fork it to your own account.
2. For deploys, connect the repo to your own Vercel account — the free Hobby tier
   is plenty for a static site like this. Alternatively the current owner can
   transfer the Vercel project to you. Vercel *team* seats require a paid plan,
   so adding people to the existing project is not the easy path.
3. Ask the current owner for push access on GitHub (Settings → Collaborators) if
   you want to keep using this repo rather than a fork.
4. Update the contact details in the Contact section of `index.html`.
