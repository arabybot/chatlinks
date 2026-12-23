# chatlinks

Links and QR codes that open a chat with a ready message, for LaTeX.

```latex
\usepackage[country=20]{chatlinks}

\whatsapplink{+20 100 123 4567}
\whatsapplink[text=Ask about this invoice, message={About invoice \#1042:}]{0100 123 4567}
\whatsappqr[message={Hello, I would like to book a table.}]{0100 123 4567}
\chatlink{telegram}{@some_name}
\chatqr{signal}{+20 100 123 4567}
```

Services: WhatsApp, Telegram, Signal, Messenger, Instagram, SMS and phone calls.

Write the number and the message as you would type them anywhere. The package takes out
spaces and hyphens, adds the country code, reads Arabic and Persian digits, encodes the
message in any language and stops with an error when a number cannot be right. It works
with pdfLaTeX, XeLaTeX and LuaLaTeX, with no other program and no shell escape.

| Command | What it does |
|---|---|
| `\chatlink[options]{service}{contact}` | writes a link |
| `\chatqr[options]{service}{contact}` | draws the QR code of the same address |
| `\whatsapplink[options]{number}`, `\whatsappqr[options]{number}` | the same for WhatsApp |
| `\chaturl[options]{service}{contact}{\macro}` | stores the address for another package |
| `\chatsetup{options}` | sets the options for the rest of the group |

Options: `message`, `text`, `country` and `qr`. The documentation is in
`chatlinks-doc.pdf`.

## Requirements

LaTeX from June 2022 or later, hyperref and qrcode.

## Tests

The tests run with three engines on TeX Live from 2022 to today, and read the links back
from a finished PDF. In a clone of <https://github.com/arabybot/chatlinks>:

```bash
bash tests/run.sh
```

## Home page

<https://arabybot.com/tools/whatsapp-link-generator?lang=en> makes a WhatsApp link and its
QR code in the browser. Questions and faults: <https://github.com/arabybot/chatlinks/issues>.

## Licence

Copyright 2026 ArabyBot <support@arabybot.com>.

This material is subject to the LaTeX Project Public License, version 1.3c or later:
<https://www.latex-project.org/lppl/>. The maintainer is ArabyBot.

The package was written with the help of an AI assistant (Claude). It has no connection
with the companies behind the apps, whose names belong to them.
