# Lines in Common

Maps of how words pass among authors across time. Built from public-domain sources.

This is a plain static site. There is no server code or database.

## How it goes online
The workflow in `.github/workflows/pages.yml` puts the site at https://meldjoy.github.io/lines-in-common/ after every change to the main branch. In Settings, then Pages, Source should say "GitHub Actions". If you use another address, change it in the link-preview tags at the top of each page.

## Try it on your own computer
The big map loads its data from separate files, so opening it by double-clicking won't work. Run `python3 -m http.server` in this folder and visit http://localhost:8000.

## License
Maps, notes and data: CC BY-SA 4.0 (`LICENSE-CONTENT.txt`). Code: AGPL 3.0 or later (`LICENSE`). See `NOTICE.md` for what each one covers.

## Sources
See `credits/index.html`. Texts are in the public domain in the United States unless the credits page says otherwise.
