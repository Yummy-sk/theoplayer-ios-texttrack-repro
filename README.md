# THEOplayer side-loaded WebVTT repro (iPhone Safari)

Minimal page: THEOplayer Web SDK 11.12.1 playing one clear HLS stream with one side-loaded WebVTT text track.

- Desktop browsers: plays, caption shown.
- iPhone Safari 27.2: `error 3001 Something went wrong during native playback.`

Open the page; it starts muted on load. No license is needed because the stream is served from cdn.theoplayer.com.
