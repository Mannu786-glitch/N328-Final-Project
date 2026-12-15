# N328 Final Project: The 1970s Fuel-Economy Shift

An interactive D3 v7 visualization of the Auto MPG dataset (392 cars, 1970–1982), with three linked views.

- `index.html`: the visualization
- `documentation.html`: design process, rationale, findings, and the embedded video
- `js/main.js`: all the D3 code (loading, cleaning, scales, axes, charts, interactions)
- `css/style.css`: styles
- `data/cars.csv`: the dataset
- `images/`: screenshots used in the documentation (add your sketches here too)

## Publish on GitHub Pages

1. Create a new **public** repository on GitHub, for example `N328-Final-Project`.
2. Upload every file and folder here, keeping the same structure.
3. Go to Settings → Pages → Source: "Deploy from a branch", choose `main` and `/ (root)`, then Save.
4. After a minute or two, the site is live at `https://YOUR-USERNAME.github.io/N328-Final-Project/index.html`.
   Submit that URL and `.../documentation.html`.

Opening `index.html` directly from your computer (`file://`) won't load the CSV. To test locally,
run `python -m http.server` in this folder and go to http://localhost:8000.

## Before submitting

- [ ] Add `images/sketch1.jpg` and `images/sketch2.jpg` (your paper sketches) and edit their captions.
- [ ] Put your name in the header of `documentation.html`.
- [ ] Record the video (see `VIDEO_SCRIPT.md`), upload it to YouTube, and replace `YOUR_VIDEO_ID`.
- [ ] Open both live URLs in Chrome and click through everything.
