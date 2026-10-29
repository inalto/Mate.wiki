# Media

Since v1.0.0 a page can hold SVG images, audio and video. SVG is an image; audio and video are a `media` element with a player.

## Inserting

- **Insert media** in the toolbar opens a file dialog filtered to audio and video (mp3, m4a, wav, ogg, mp4, webm).
- Drop files on the page, or paste files from the file manager. Pasted SVG markup (text starting with `<svg`, or `<?xml` then `<svg`) is stored as an SVG image.
- The limit is 256 MB per audio or video file (images stay at 25 MiB, PDFs at 50 MiB). A larger file shows a toast with the limit.
- The file type is decided from the file's content, not only its name. The player kind (audio or video) follows the extension when it is known, because some audio files (an `.m4a`, for example) can look like video to a content sniffer.

## Players

- Audio gets a 320 by 56 box; video a 480 by 270 box. The video picture is **letterboxed** inside the box and keeps its own ratio. A video file with no picture (audio-only mp4 or webm) switches to the audio player once its metadata loads.
- Players are live HTML `<audio controls>` and `<video controls>` elements drawn over the canvas and positioned from the camera, so they follow pan and zoom.
- **Pointer rules.** With the **cursor** tool the player receives the pointer (play, seek, volume). A **10 px strip along its top edge** is not part of the player: press there to select it. With any other tool the pointer goes to the canvas, so you can draw across a player or lasso it; ink under the player stays hidden until the player is moved. Mouse-wheel and trackpad pinch over a player still pan and zoom the page.
- A selected player moves, resizes, copies, deletes and undoes like an image. The eraser removes media under the same rule as images (**Erase images** in Settings, off by default).

## SVG

- An SVG is drawn through an image element, so scripts inside it never run.
- An SVG without `width` and `height` takes its size from the `viewBox` at a width of 400 px (400 by 300 if there is no view box either).

## Export and archives

- PNG, SVG and PDF exports and page thumbnails show a **placeholder** for audio and video: a rounded box with a play symbol and the title. Players themselves are not drawn. LaTeX export skips media.
- `.mate` archives carry audio and video files like images, so a shared book plays on the other side. Archives with video can be large; the archive size limits still apply (see [[Data Model]]).

## Playback and the asset protocol

Files live in the app's asset folder and play through Tauri's asset protocol. The content security policy allows `media-src 'self' asset: http://asset.localhost blob:`. If a player stays empty, check that the file still exists and that the system web view supports its format (see Limits).

## Limits and notes

- Codec support depends on the system web view: WebView2 on Windows, WebKit on macOS and Linux, Android System WebView on Android. mp3 and mp4 (H.264 video, AAC audio) are the safest choices.
- Players are not part of exports; only the placeholder is.
- Playback only: no trimming, waveform or captions.
- Not yet checked on real devices: playback through the asset protocol on each platform (see [[Roadmap]]).

See also [[Data Model]] (the media element) and [[Architecture]].
