THE STORY OF JP - birthday documentary website

FOLDER (keep it exactly like this, do not move index.html on its own):
  index.html
  videos/btech-memories.mp4
  audio/Happy-Birthday.mp3
  images/childhood/  images/diploma/  images/b.tech/
  serve.py, start-windows.bat, start-mac-linux.sh   (optional helpers)

HOW TO RUN
1. Unzip the whole folder first (do not open index.html from inside the zip).
2. Easiest: double-click index.html. It opens in Chrome, Edge or Firefox.
3. If the video or music does not play, run it through the small local server:
   - Windows: double-click start-windows.bat (needs Python installed)
   - Mac/Linux: run ./start-mac-linux.sh
   - or in a terminal inside this folder: python serve.py  ->  http://localhost:8000
4. To put it online, upload the whole folder to Netlify Drop, Vercel or GitHub Pages.

NOTES
- Phones: open the hosted link in Chrome/Safari. Opening a downloaded .html inside WhatsApp, Telegram or
  Files previews usually blocks scripts and shows a blank page.
- Fonts come from Google Fonts, so the headings use their normal look only when online.
- The page keeps working if a photo file is missing: it shows an "Add your photo" placeholder.
