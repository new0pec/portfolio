# portfolio

KIWABA CONSULTING's portfolio: one static page (`index.html`, Portuguese and English) showing six apps on a 3D card that ripples like water (WebGL2, no libraries). Each app opens as its own page inside the site (`/#lumio`), and a plain list below links to every app, also when WebGL is missing.

App texts, links and colours are in the `apps` array, screenshots in `shots/`. The list in the HTML repeats the names and English texts, so change both. No build step; deploy the folder as-is (Vercel, framework "Other").
