[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/gshop0164-commits/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/gshop0164-commits/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

# The World Front — Friday, 27 November 2026

A front-page newspaper infographic summing up the world news of Friday,
27 November 2026, in one image. The masthead names the day; the lead story is
the drone attack in Kuwait that killed two Italian technicians, and eight more
stories plus four briefs fill the page below it.

## The stories

1. **Drone strike kills two Italians in Kuwait; Iran blamed** (lead) — Kuwaiti
   and Italian authorities attribute the attack on a metal plant to Iran, as
   Gulf flights are rerouted and two tankers are hit by mines near Oman.
2. **US trading partners reject new tariff justification** — China, Japan and
   others reject Washington's case for tariffs on 14 economies.
3. **Trump urges Putin to end aggression across Europe** — Trump and NATO chief
   Mark Rutte press Moscow not to escalate the war in Ukraine.
4. **Hamas weighs response to escalating Israeli strikes** — Hamas to consult
   Palestinian factions as nine are killed in Gaza despite the ceasefire.
5. **Pablo Hernández de Cos chosen as next ECB president** — European leaders
   pick the Spaniard as EU budget talks snag on Ukraine aid.
6. **Ebola outbreak in DR Congo passes 12,000 cases** — 12,021 cases, 5,904
   deaths, as fighting forces aid workers to evacuate.
7. **Sanofi seals $41 billion Insmed buyout** — the year's biggest biopharma
   deal, as global stocks rally into Thanksgiving.
8. **North Korea reportedly suspends military aid to Russia** — even as Kim
   Jong Un calls for wider deployment of tactical nuclear weapons.
9. **Britain contacts 100,000 veterans over military readiness** — veterans
   asked to update details and join defence drills.
10. **Briefs** — Thanksgiving blizzard on the US East Coast; New Zealand's
    coalition one seat short; Sinner's knee surgery; Apple pulls the MiniMax
    chatbot.

## How it is built

`render.html` is pure HTML/CSS with an inline SVG illustration — no external
assets, no network. A headless Chromium screenshot at 1024×1024 produces
`entry.png`; `main.ts` (Node 22, standard library only) validates the PNG
(1024×1024, ≤1 MiB) and copies it to the output folder, so both runs write
identical bytes.
