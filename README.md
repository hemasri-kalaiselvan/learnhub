# LearnHub

A personal learning hub that works on phones and desktops. It starts with an SQL notebook:
sample tables, queries, outputs and short explanations, grouped into Beginner, Intermediate and Advanced.

## Features

- Home screen with subjects (SQL now, Python coming)
- Responsive layout for mobile and desktop, light theme
- Labels per level (B1, I1, A1) with totals
- Frozen header, hamburger menu with searchable question titles, back-to-top button
- Collapse / expand each level or each question
- Installable (PWA) and works offline after the first visit

## Run it

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Publish free with GitHub Pages

1. Create a repository named **LearnHub** on GitHub.
2. Upload all files in this folder (on a phone: Add file, then Upload files).
3. Go to Settings, then Pages. Under "Build and deployment", choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and Save.
4. After a minute your site is at `https://<your-username>.github.io/LearnHub/`.

## Add a question

Open `index.html`, find the `data` object in the script, and add a row to `beginner`, `intermediate` or `advanced`:

```js
["Question text", ["B"], "SELECT ...;", ["col1","col2"], [[1,"a"]], "Short explanation."]
```

The second item lists which sample tables to show (keys in the `T` object).

## Add a new subject

1. In `index.html`, copy the `<main id="pyView" ...>` block, rename its id (for example `jsView`) and its title.
2. Add the id to the `views` list in the script.
3. Add an entry to the `subjects` list with its name, the view id and a short info text.
