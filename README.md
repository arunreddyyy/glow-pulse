# After Glow

Tap anywhere on a black screen and a ring of glowing light spreads out.

## Description

After Glow is a very small animation. The screen is black. When you tap or click, a thin glowing ring starts at that spot and grows until it fades away at the edge of the screen.

Every tap picks a new colour, a bit different from the last one. When rings overlap, their light adds together, so a few quick taps make a nice glowing mix.

It uses plain HTML, CSS and JavaScript, so there is nothing to install. It works with a mouse or a finger.

### Screenshots

https://github.com/arunreddyyy/glow-pulse/blob/3644ca29f231a20a78b1043dbe3c35ba9b0dc6bb/Screenshot%20(179).png
https://github.com/arunreddyyy/glow-pulse/blob/3644ca29f231a20a78b1043dbe3c35ba9b0dc6bb/Screenshot%20(180).png
https://github.com/arunreddyyy/glow-pulse/blob/3644ca29f231a20a78b1043dbe3c35ba9b0dc6bb/Screenshot%20(181).png

## Getting Started

### Dependencies

- A modern browser (Chrome, Firefox, Safari or Edge)

### Installing

- Download or clone this repo
- Keep `index.html`, `script.js` and `style.css` in the same folder

```
git clone https://github.com/arunreddyyy/glow-pulse.git
```

### Executing program

- Open `index.html` in your browser
- Click or tap anywhere to send out a ring

## Help

**I only see a black screen.**
That is normal. Nothing happens until you tap or click.

**The rings are too fast, too thin or too dim.**
Change these in `script.js`: `r.r += 4` is the speed, `g.lineWidth = 3` is the thickness and `g.shadowBlur = 18` is the glow.

**The rings are faster on my other screen.**
The speed depends on the screen refresh rate, so a 120 Hz screen looks faster than a 60 Hz one.

## AI Usage

I used AI to help with two parts of script.js: the fit() and the lines that draw the glowing ring.

I wrote the rest myself. The estimated AI share of the project code is about 13%.

## License

This project is licensed under the MIT License - see the LICENSE file for details
