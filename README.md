# Mikla’s Terminal Portfolio

```text
mikla@portfolio:~$ help
```

A personal portfolio you navigate by typing. No menus to dig through: open the terminal, run `help`, and see where it takes you.

**[Open the live terminal →](https://miklapl.github.io/portfolio/)**

[![Screenshot of Mikla’s terminal portfolio in Racing Yellow, with the ASCII welcome art and help output](docs/terminal-preview-yellow.png)](https://miklapl.github.io/portfolio/)

## A few commands to try

| Command | What it shows |
| :--- | :--- |
| `about` | A short introduction, from cybersecurity to bass guitar |
| `projects` | What I’m building, including a Raspberry Pi DNS sinkhole |
| `education` | My studies and specializations at WSB Merito Gdańsk |
| `contact` | My LinkedIn profile |
| `toucan` | His majesty |

Use **↑ / ↓** to revisit commands, **Tab** to complete a unique match, or `clear` to start with a clean screen. The five dots next to **MIKLA** switch between Racing Yellow, Retro Amber, Phosphor Green, Midnight Cyan, and Neon Purple.

## Behind the prompt

I created this portfolio to test what GPT 6.2 Sol can do in the Pi Harness.

Built with **React**, set in **JetBrains Mono**, and served as a static site on **GitHub Pages**. The welcome screen types itself out and respects reduced-motion settings. The shell is simulated: it never runs commands on your computer.

This repo contains the deployed build. Open `index.html` directly for an offline preview; no server or setup is needed.

Terminal layout inspired by [navnee1h/terminal-portfolio](https://github.com/navnee1h/terminal-portfolio).
