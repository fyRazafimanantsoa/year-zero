# Year Zero

A pixel-art world simulator for the desktop. Plant a seed, pick a few rules and world elements, and watch nations grow, fight, invent, spread plagues and reach for space, year by year.

The world runs fully offline. An optional **AI Chronicler** chat can steer history when you connect an AI provider.

## Download

Both files are in this folder: **https://gofile.io/d/2VSTOQfi**

- **Windows (64-bit, portable zip):** download `YearZero-1.1.0-win-x64-portable.zip`, unzip it, then open `Year Zero.exe`. No installer or admin rights are needed. Settings are saved in `%APPDATA%\Year Zero`.
- **Linux (64-bit AppImage):** download `Year Zero-1.1.0.AppImage`, make it executable with `chmod +x "Year Zero-1.1.0.AppImage"`, then double-click it.

The builds are not code-signed, so Windows SmartScreen or Linux may show a first-run warning. The Windows zip was packaged on Linux and has not been run on Windows; the Linux AppImage was run and tested.

## What is new in 1.1.0

- **Choose 8, 12, 16, 20 or 24 nations** on the start screen. Every living nation appears in the Great powers list and can be pinned.
- **World powers:** five offline buttons on the selected nation card. **Inspire** boosts research, **Bounty** adds 12% population, **Plague** starts an outbreak, **Volcano** wakes a mountain, and **Peace** ends a war for that nation.
- **More Chronicler shortcuts:** Make peace, Send a plague and New world of 20 nations. The AI can also set `nationCount` when it makes a new world.

## The AI Chronicler

Open the **AI Chronicler** button at the top right, then **Settings**. Choose a provider and paste your API key:

- OpenAI, Anthropic (Claude), Google Gemini
- OpenRouter, Groq, Mistral and other OpenAI-compatible APIs
- Ollama or another local server (no key needed)

The key is stored only on your computer in the app's settings file. It is encrypted with the operating system key store when one is available, and falls back to a private local file when it is not. AI requests are sent from the desktop app, so there are no browser CORS problems.

### What the AI can do

The Chronicler reads a compact summary of the world every turn (year, nations, cities, technologies, wars, neighbours, elements, recent events). It replies with a short message and up to 4 actions from a fixed rulebook:

| Action | Effect |
| --- | --- |
| `advance_years` | Run the simulation forward up to 200 years |
| `set_speed`, `pause`, `resume` | Control time |
| `add_element` | Add a live world element (`fertile`, `harsh`, `plagueAge`, `volcanic`, `golden`, `conquest`) |
| `steer` | Temporarily boost or weaken research, growth, expansion, aggression, happiness or stability |
| `inspire` | Raise a nation's IQ and mood |
| `grant_tech` | Give a nation an invention it can already reach |
| `incite_war`, `make_peace` | Start a war between neighbours, or end one |
| `plague`, `volcano` | Seed an outbreak or wake a volcano |
| `change_population` | Nudge a nation's population up or down |
| `new_world` | Start a fresh world with a new seed, conditions and nation count (8 to 24) |

Turn on **Auto-run** to let the Chronicler act as game master every few seconds. It switches itself off if a request fails.

Any sentence in **Add your own condition** is passed to the AI every turn as a rule it should enforce through its actions (for example: "Dragons sleep under the mountains"). Without an AI connection, that custom sentence has no effect; the built-in rules and elements still work offline.

## Make worlds different

On the start screen you can set the seed, rules, world elements, nation count and sea level:

- **Rules:** Everyone is a genius (IQ 200), Mild plagues, Restless world.
- **World elements:** Fertile earth, Harsh world, Plague age, Restless earth, Golden age, Age of conquest.
- **Nations:** 8, 12, 16, 20 or 24.
- **Sea level:** low, balanced or high, which changes the shape of the land.
- **Custom condition:** free text for the AI Chronicler.

The same seed, rules, elements and nation count always produce the same history.

## World powers (no AI needed)

Pin a nation on the map or in the Great powers list, then use a button on the nation card:

- **Inspire:** boosts that nation's current research.
- **Bounty:** adds 12% to its population.
- **Plague:** starts an outbreak in its capital.
- **Volcano:** wakes a mountain near its land.
- **Peace:** ends a war that involves that nation.

The result appears under the buttons and in the Chronicle.

## Run from the project folder

If you have the full project folder with the source code:

```
npm install
npm start                  # open the desktop app
npm run dist:linux         # build the Linux AppImage
npm run dist:win:portable  # build the Windows portable zip
```

Open `index.html` in a browser for a limited browser version (settings stay in that browser).

## Project layout

- `electron/main.js` — desktop window, local settings, AI requests
- `electron/preload.js` — safe bridge exposed to the page
- `js/simulation.js` — world engine (nations, cities, wars, tech, plagues, elements)
- `js/world.js`, `js/rng.js` — seeded terrain and random numbers
- `js/renderer.js` — pixel map and population chart
- `js/ai-providers.js` — adapters for OpenAI-compatible, Anthropic, Gemini and Ollama
- `js/app.js` — start screen, panels, AI drawer and action handling
- `scripts/` — build helpers, mock AI server and dev checks
