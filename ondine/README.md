# Ondine: a salon you book by touching the hair

![Long caramel waves beside the booking controls](preview.jpg)

Most booking pages are forms. Here the hair is the interface. You comb it, change its shade, length, and wave, and drag the sun across the day to pick a time. When you book, the hair gathers into a braid.

![The hair gathered into a braid after booking](braid.jpg)

## What is happening on screen

- Up to 123,000 separate strands on a computer and 36,000 on a phone, drawn live with WebGL 2
- Neighbouring strands share one smooth wave, so they move together and do not pass through each other
- Strands cast shadows on each other, and light shines through when the sun is behind them
- Fourteen shades that change from root to tip
- The page lowers its own detail when a device is slow

There are no libraries, images, or video files in the page. It is one HTML file.

## Run it

Download `index.html` and open it in a browser. It needs an internet connection only for its two fonts.

## How I built it with AI

I directed Claude through several rounds and judged each one by eye.

1. The first version had thick strands and harsh shine, so I asked for finer hair and softer light.
2. Locks were crossing through each other. The cause was a separate random wave in each lock, and the fix was one shared wave.
3. The picture tired the eyes. Flickering grain and strong contrast between neighbouring hairs were the reasons, and both were reduced.

Ondine is an invented salon. Openings are samples, and nothing you type is sent.
