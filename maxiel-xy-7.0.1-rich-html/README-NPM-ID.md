# Maxiel-xy Baileys 7.0.1 — Native Flow

This fork adds Native Flow button support directly to `sock.sendMessage()`.

## Install from npm

The npm package name in package.json is `maxiel-xy`, so install it with:

```bash
npm install maxiel-xy@7.0.1
```

`npm i maxiel-xy/baileys` is **not** npm-registry package syntax. npm interprets `owner/repository` as a GitHub shorthand. For the existing repository `shamiunalim/Maxbail`, that form would be:

```bash
npm install shamiunalim/Maxbail
```

## Native Flow example

```js
await sock.sendMessage(m.key.remoteJid, {
  text: '77',
  buttons: [
    {
      name: 'quick_reply',
      buttonParamsJson: JSON.stringify({
        display_text: 'MENU',
        id: '.menu'
      })
    }
  ]
}, { quoted: m })
```

## Publish from Termux

Run these commands from the extracted project directory:

```bash
pkg update && pkg upgrade -y
pkg install nodejs-lts git -y
node -v
npm -v
npm install
npm run build
npm login
npm whoami
npm publish
```

The npm account must own or have publish access to the unscoped package name `maxiel-xy`. If the name is already owned by another account, publishing will be rejected; do not try to bypass ownership. Use a package name you control and update `package.json` instead.

After a successful publish, install it in the bot project with:

```bash
npm install maxiel-xy@7.0.1
```

If npm asks for a one-time password, enter the OTP from the configured authenticator/email. Never share the npm password or OTP.
