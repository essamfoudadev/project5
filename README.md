# THE LAB

ملخص بالعربي: لاندنج بيدج بنمط Neo-Brutalism بـTailwind: نافبار ثابت، هيرو، وحدات بحث، أرقام، وكروت فريق.

A one-page landing site for a fictional research lab, in a neo-brutalist style: heavy black borders, hard offset shadows, high-contrast blocks. Fixed navbar, a yellow hero with a status card, three research module cards, a black statistics band, four scientist cards whose social icons appear on hover, and a footer with a contact form, contact details and a decorative satellite panel.

## Stack

- HTML in one file, `index.html`
- Tailwind CSS through the Play CDN (`cdn.tailwindcss.com`), so the layout and colours are utility classes in the markup
- Font Awesome 6 from cdnjs for the icons
- About 30 lines of inline CSS for the reusable pieces (`.neo-border`, `.neo-shadow`, `.neo-box`, `.neo-btn`), no build step

## Run it locally

```bash
git clone https://github.com/essamfoudadev/project5.git
cd project5
python3 -m http.server 8000
```

Open http://localhost:8000. It needs a network connection for the two CDNs.

## What is deliberately out of scope

- A marketing page only: no backend, no routing, no second page.
- The contact form submits nowhere and every social link is `#`.
- The statistics and the four scientists are placeholder content.

## Note on the files

`css/stley.css` and `img/` are a copy of the Electro-Tech store assets and nothing on this page uses them: `index.html` loads only the Tailwind CDN and its own inline style block. They can be deleted.

## Next

Compile Tailwind with its CLI instead of the Play CDN, which is meant for prototyping, and point the form at a real endpoint.
