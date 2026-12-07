Lilies That Never Wilt

A standalone, animated WebGL bouquet of lilies drawn from points and lines. Golden pollen rises from the flowers to write a short message, letter by letter, and one lily slowly withers. The page is white-label: the recipient's name and the messages can be changed without touching the scene.

## Run

No build step, dependencies, or package manager are required. Serve this folder with any static HTTP server, for example `python3 -m http.server`, and open `index.html` in a modern browser with WebGL enabled. Opening the file directly from disk also works, but browsers block reading `content.json` from `file://`, so the message will not appear.

## Controls

- Use the pointer to rotate the bouquet and see the flowers from another angle.
- Scroll or pinch to zoom.
- Tap or click to move the message along: complete the text, dissolve it, then skip to the next one.
- Press `Space` to pause and `R` to restart the withering.
- Add `?t=90` to the URL to jump ahead in time.
- Resize the browser window to adjust the canvas.

The scene is generated in the page with a fixed random seed, so its geometry is repeatable between loads.

## Personalize

All texts live in `content.json`; `index.html` has no personal data. Edit the file and redeploy:

```json
{
  "title": "Lilies That Never Wilt",
  "lang": "en",
  "phrases": ["First message", "Second message", "Happy birthday"],
  "petalPhrase": 2
}
```

- `title`: browser tab title.
- `lang`: page language.
- `phrases`: shown once each, in order. The last one stays on screen.
- `petalPhrase`: the phrase, counting from 1, during which the withering lily drops a petal. Use `0` for never.

If `content.json` is missing or invalid, the bouquet still renders, without text.

The same fields can be overridden from the URL, so one deployment can serve several people:

| Parameter | Effect |
| --- | --- |
| `msg` | One phrase. Repeat it for several phrases: `?msg=Hello&msg=Happy%20birthday`. |
| `title` | Browser tab title. |
| `petal` | Same as `petalPhrase`. Custom `msg` phrases turn the petal off unless this is set. |

## Original Creator

Instagram: [@art.diaryy._](https://www.instagram.com/art.diaryy._/)

## Contributor

instagram: [@arthurandradec] (https://www.instagram.com/arthurandradec?bqrl=aXY3NTV3YnZqcm9z&utm_source=qr)
(I implemented the ability to spin the entire bouquet, and I added more flowers beyond just the lilies in the bouquet-of-flowers branch.)

If you would like to contribute, please fork the repository and submit a pull request. All contributions are welcome, including bug fixes, performance improvements, and new features.
