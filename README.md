# Mikla — Portfolio

A bilingual, terminal-style personal portfolio built with React. It’s a static site: commands run inside the page, not on your device.

**[Open the portfolio](https://miklapl.github.io/portfolio/)**

[![Portfolio preview in the Racing Yellow theme, showing the language switch and help output](docs/terminal-preview-yellow.png)](https://miklapl.github.io/portfolio/)

## Getting started

- **Desktop:** Type `help` and press Enter. Press **Tab** to complete a unique command or use **↑ / ↓** to revisit past commands.
- **Mobile:** Tap the highlighted `help` text, then tap a command in the list. You can also type commands.
- **Language and theme:** Use **EN / PL** in the top-right to switch languages. The interface and existing output translate without changing what you type. The color dots switch themes.

## Commands

| Command | What it shows |
| --- | --- |
| `help` | Available commands |
| `about` | A short introduction |
| `projects` | Current and past projects |
| `education` | Education and training |
| `certs` | Certifications and progress |
| `contact` | How to get in touch |
| `albums` | Most-listened albums |
| `gigs` | Concerts I attended :) |
| `toucan` | A toucan rendered in ASCII art |
| `clear` | Clears the terminal transcript |

## What’s new

- **English and Polish:** The switch remembers your choice. The “Hello friend.” greeting and browser tab title stay unchanged.
- **Typo recovery:** If you type `projets`, the terminal suggests `projects` and asks `[y/n]`. Type or tap `y` to run it, or `n` to dismiss it.
- **Concert gallery:** `gigs` shows three photos from Metallica in Chorzów, Poland · May 2026. Open a thumbnail to see the full photo, then close it with **×** or **Esc**.
- **Filename-style output:** Mr. Robot–inspired labels such as `showing-gigs.zip` appear above command results. They’re labels, not downloads.
- **Welcome screen:** A larger MIKLA wordmark, more space below the greeting, and a phone-icon hint for touch controls.

<details>
<summary>ASCII art Easter eggs (spoilers)</summary>

- Click or tap the welcome cat five times for a brief rainbow effect and a meow.
- Run `toucan`, then click or tap the bird five times for a golden spotlight and a ten-second opera clip.

</details>

## Preview this repository

This repository contains the static site served by GitHub Pages. Open `index.html` in a browser to preview it locally. No backend or environment variables are required.

Inspired by [terminal-portfolio](https://github.com/navnee1h/terminal-portfolio).
