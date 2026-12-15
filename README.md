# Jar candle guide

Plain static copy of the jar candle guide, served by GitHub Pages at
https://yzhao257.github.io/jar-candle/ so workshop QR codes open in any phone browser
(the claude.ai artifact link opens the Claude app instead, when it is installed).

- `index.html` is the whole app. `qr.js` makes the QR codes.
- Workshop settings live in the link after `#`. Host setup is at `#host-setup`.
- The same `index.html` also runs as the claude.ai artifact. Workshop links made in either place point here.

## Syncing edits
The claude.ai artifact is edited too. After any change there, copy its `index.html` here
(replace the file and commit). Keep the line `const APP_URL = "https://yzhao257.github.io/jar-candle/";`
and the download fallback (`plainDL`) when copying.
