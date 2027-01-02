# Portrait video from the GPX files of a hiking holiday

hike-recap turns several GPX files into a 1080 × 1920 video. In it, the tours are drawn one after another on a shared map.

## why

The free plans of many map services add a logo or restrict use in videos. That is impractical for a short holiday video.

hike-recap therefore draws the map itself. It computes the relief and contour lines from public elevation data, while land cover and labels come from OpenStreetMap. The frame only contains a short line naming the data sources, because their licences require it.

## quickstart

```bash
pnpm fetch:geodata && pnpm ingest && pnpm render
```

The commands download the geodata, read the tours and create an MP4 file. The repository includes an example walk with eight stages, so you can try it right away.

## features

- **No map service needed** — You need neither an account nor an API key.
- **Fitting view** — The video starts close to the first tour. Before each later one, the view widens so that all previous tours stay visible.
- **Even pace** — Longer tours get more time, so the dot on the map always moves at the same speed.
- **Summits you climbed** — Labels appear on the summits a tour actually passes.
- **Other regions and languages** — Zoom and colours follow the data. The wording in the video comes from a locale file.

## scope

hike-recap only produces this one kind of video. Editing, music and title cards are not part of it. You enter distance, ascent, descent and duration yourself in a file next to the GPX files, because many exports do not contain reliable values for them.

## install

```bash
git clone https://github.com/TitusKirch/hike-recap.git
cd hike-recap
pnpm install
pnpm exec playwright install --with-deps chromium
```

Node 24 and pnpm 12 are required.
