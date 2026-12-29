# fpt-media

Holding area for [First Principles Tutor](https://www.youtube.com/@FirstPrinciplesTutor) lesson films on their way to YouTube.

## What is here

- `main` holds this note and nothing else.
- `media` holds one lesson at a time, the one being posted:
  - `film.mp4`: the 16:9 film
  - `thumbnail.jpg`: the 1280×720 thumbnail
  - `captions.en.srt`: timed captions
  - `lesson.json`: the lesson's id, title, description and the film's SHA-256

Each new lesson replaces the last one on `media` as a single fresh commit, so the repository stays small. The full set of finished lessons is kept on the channel owner's own computer, not here.

## Why it exists

The posting loop works in a browser. YouTube Studio's upload page can only attach a film it can fetch from a web address, so each film waits here, at a public address, until Studio has taken it.

## Using what is here

The films are the channel's own work. Watch them on the channel. Corrections are welcome in the comments there.
