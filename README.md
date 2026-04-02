# vencord-splitlargemessages

Unofficial Vencord userplugin that splits oversized messages on send.

## Install

Follow Vencord custom plugin setup guide:
https://docs.vencord.dev/installing/custom-plugins/

Then clone this repo into `src/userplugins`:

```bash
cd src/userplugins
git clone https://github.com/khayem487/vencord-splitlargemessages.git
```

Build/inject Vencord per the guide and enable `SplitLargeMessages`.

## Features

- Keeps long pasted text editable
- Splits on send when over limit
- `/split` custom delimiter support
- Live message counter badge

## License

AGPL-3.0

## Preview

![SplitLargeMessages preview](./preview.png)

