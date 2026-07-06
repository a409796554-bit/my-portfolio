# CREATE vs RTF — Interactive Prompting Guide

An animated, single-page presentation comparing two AI prompting frameworks, **CREATE** (Context, Request, Examples, Audience, Tone, Evaluation) and **RTF** (Role, Task, Format), guided by an animated mascot named Pixel.

## Run it

```bash
npm install
npm start
```

Then open **http://localhost:3000**.

## Project structure

```
/project
├── index.html          # landing page + slide deck shell
├── css/style.css        # all styling, design tokens, animations
├── js/
│   ├── app.js            # fetches slide data, renders slides, nav/autoplay/theme
│   ├── character.js       # Pixel the mascot: walk/wave/jump/point/speech bubble
│   └── animation.js       # background particles + typing-text effect
├── images/
│   ├── create-visual.svg  # diagram for the CREATE slide
│   └── rtf-visual.svg     # diagram for the RTF slide
├── backend/
│   ├── server.js          # Express entry point
│   ├── routes.js          # /api routes
│   └── data.json          # all slide content — edit this to change the deck
└── package.json
```

## API

- `GET /api/presentation` — full payload (meta + slides)
- `GET /api/slides` — array of slides
- `GET /api/slides/:id` — one slide
- `POST /api/slides` — add a new slide (send a JSON body with at least `type` and `title`; an `id` is assigned automatically)

## Adding a new slide

POST a JSON object to `/api/slides`, or edit `backend/data.json` directly and restart. Supported `type` values: `intro`, `create`, `rtf`, `visual`, `comparison`. Look at `js/app.js`'s `templateFor()` function to add a new type.

## Notes

- Dark mode is the default; the theme toggle (top-right, or on the landing page) switches to light.
- Keyboard: **←/→** to navigate, **Space** to toggle autoplay.
- Respects `prefers-reduced-motion` — particles, typing, and gestures shorten to instant when it's set.
