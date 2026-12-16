# Nritya

A notebook for Bharatanatyam dancers. Customise a hardcover cover, open the book,
search for a piece (for example a padam), read the lyrics line by line with
meanings, and write and record how you enact each line.

This is a single-page web app. The whole app is one file: `index.html`.
There is nothing to install and nothing to build.

## Run it on your computer

Double-click `index.html`. It opens in your browser.
(The camera works best when the site is hosted on https, for example on Vercel.)

## Host it

See `HOSTING-GUIDE.md` for step-by-step instructions for GitHub and Vercel.

## What works when it is hosted outside Claude

Works:
- Cover: colour, symbol, photos, name
- Opening the book, page turns, tabs
- Searching the built-in piece (Aduvum Solluvāl), pasting your own lyrics,
  loading a .txt lyrics file
- Writing your enactment, recording or uploading a clip per line, practice mode
- Piece details, line repeats, delete with undo

Needs Claude, so it is switched off outside claude.ai:
- Translate to Hindi / Malayalam / Telugu / Kannada and interface translation
- Reading lyrics from a photo
- Voice dictation and voice search

Your notes and clips are not saved. Refreshing the page starts fresh.

## Fonts

Fonts (Marcellus, DM Sans, Kalam) load from Google Fonts, so the site needs an
internet connection to look right.
