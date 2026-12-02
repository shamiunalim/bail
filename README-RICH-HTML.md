# Maxiel-Xy Rich HTML API

This fork adds `sock.sendRichHtml()` for Rich HTML responses.

## Basic

```js
const html = `
<!doctype html>
<html>
<head><meta name="viewport" content="width=device-width,initial-scale=1"></head>
<body>
  <h2>MAXIEL AI & CLOUD</h2>
  <img src="./assets/banner.jpg">
  <video controls poster="./assets/banner.jpg">
    <source src="./assets/gameplay.mp4" type="video/mp4">
  </video>
</body>
</html>`

await sock.sendRichHtml(
  m.key.remoteJid,
  {
    html,
    audio: './games/hillclimb/assets/bgm.mp3'
  },
  {
    quoted: m
  }
)
```

## Local assets

Relative `src`, `poster`, and `href` values are resolved from `baseDir` (default: `process.cwd()`) and converted to data URIs when possible.

```js
await sock.sendRichHtml(jid, {
  html,
  baseDir: './games/hillclimb',
  audio: './assets/bgm.mp3'
}, { quoted: m })
```

## Explicit placeholders

HTML can use `{{image}}`, `{{video}}`, and `{{audio}}` when the corresponding resource is supplied:

```html
<img src="{{image}}">
<video controls src="{{video}}"></video>
<audio controls src="{{audio}}"></audio>
```

```js
await sock.sendRichHtml(jid, {
  html,
  image: './assets/banner.jpg',
  video: './assets/gameplay.mp4',
  audio: './assets/bgm.mp3'
}, { quoted: m })
```

`quoted: m` is converted internally into the Rich Message `contextInfo` so the Rich HTML response is attached as a reply to the referenced WhatsApp message.

## Build

```bash
npm install
npm run build
```

The package publishes the generated `lib/` directory as usual.
