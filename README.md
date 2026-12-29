# JP Associates website

Website of JP Associates, a real estate business in Ranaji Enclave, Najafgarh, New Delhi. It is one HTML page with video tours, an EMI calculator and a WhatsApp enquiry form. There is nothing to install or build.

## Files

- `index.html`: the whole page (text, styles and script)
- `media/tour-*.mp4`: full video tours
- `media/loop-*.mp4`: short clips on the first screen
- `media/*.jpg`: room photos

## See it on your computer

Run `python3 -m http.server` in this folder and open http://localhost:8000

## Put it online with GitHub Pages

1. Open **Settings > Pages** in this repository.
2. Under **Branch**, choose `main` and `/ (root)`, then **Save**.
3. The site address appears on the same page after a short wait.

## Add or change a home

Open `index.html` and find `const H=[`. Each home is one entry with its title, description and rooms. A room is `[name, seconds into the video, photo name]`.

For a home with id `abc`, add these to `media/`:

- `tour-abc.mp4` and `loop-abc.mp4`
- `abc-living.jpg` and one photo for each other room

## Change the gold shooting stars

Open `index.html` and find `gap=[.3,.9]`. These are the shortest and longest waits, in seconds, between two stars. Raise them for fewer stars.
