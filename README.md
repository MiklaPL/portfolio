# Mikla — Portfolio

A bilingual, terminal-style personal portfolio built with React. It’s a static site: commands run inside the page, not on your device.

**[Open the portfolio](https://miklapl.github.io/portfolio/)**

[![Portfolio preview in Racing Yellow showing the help command and the full list of available commands](docs/terminal-help-showcase.png)](https://miklapl.github.io/portfolio/)

## Getting started

- **Desktop:** Type or click `help`, then press **Enter**. Clicking a command in the help list fills the prompt; press **Enter** to run it.
- **Mobile:** Tap `help`, then tap any listed command to run it immediately. You can also type a command and press **Enter**.
- **Keyboard shortcuts:** Press **Tab** to complete a unique command or use **↑ / ↓** to revisit past commands.
- **Language and theme:** Use **EN / PL** in the top-right to switch languages. The interface and existing output translate without changing what you type. The color dots switch themes.

## Commands

| Command | What it shows |
| --- | --- |
| `help` | Available commands |
| `about` | A short introduction, game characters, and Mookla’s Raider.IO snapshot |
| `projects` | Current and past projects |
| `education` | Education and training |
| `certs` | Certifications and progress |
| `contact` | How to get in touch |
| `albums` | Most-listened albums |
| `gigs` | Concerts I attended :) |
| `toucan` | A toucan rendered in ASCII art |
| `secrets` | Easter egg discovery progress without spoilers |
| `settings` | Controls for the intro and filename animations |
| `clear` | Clears the terminal transcript |

## Highlights

- **English and Polish:** The switch remembers your choice. The “Hello friend.” greeting and browser tab title stay unchanged.
- **Typo recovery:** If you type `projets`, the terminal suggests `projects` and asks `[y/n]`. Type or tap `y` to run it, or `n` to dismiss it.
- **Concert gallery:** `gigs` shows three photos from Metallica in Chorzów, Poland · May 2026. Open a thumbnail to see the full photo, then close it with **×** or **Esc**.
- **Filename decoder:** Filename-style labels scramble, resolve, and briefly hold still. The effect follows the selected theme and respects reduced-motion preferences.
- **Local preferences:** Animation settings and Easter egg progress are saved in your browser. No account is needed.
- **WoW profile:** The Restoration Shaman card links to Mookla’s Raider.IO profile on Burning Legion (EU). The displayed score is a snapshot from the published build, not a live request.

<details>
<summary>ASCII art Easter eggs (spoilers)</summary>

- Click or tap the welcome cat five times for a brief rainbow effect and a meow.
- Run `toucan`, then click or tap the bird five times for a golden spotlight and a ten-second opera clip.

</details>

## Preview this repository

This repository contains the static site served by GitHub Pages. Open `index.html` in a browser to preview it locally. No backend or environment variables are required.

Inspired by [terminal-portfolio](https://github.com/navnee1h/terminal-portfolio).
