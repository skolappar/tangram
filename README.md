# Tangram

Tangram is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://tangram.skolappar.org** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/tangram

> Tangram (qīqiǎobǎn 七巧板) är ett läggpussel från Kina: sju bitar ur en kvadrat blir en katt, en båt eller en raket. Dra, vrid och vänd bitarna – 23 figurer, alla 13 konvexa former, tips från Kotten. Geometri för fk–9, fungerar offline.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Tangram (qīqiǎobǎn 七巧板) är ett läggpussel från Kina: sju bitar ur en kvadrat blir en katt, en båt eller en raket. Dra, vrid och vänd bitarna – 23 figurer, alla 13 konvexa former, tips från Kotten. Geometri för fk–9, fungerar offline.

![Tangram](https://www.skolappar.org/images/234570a3963795c8d929ab8544e45af0.png)

**Spela:** https://tangram.skolappar.org · **På Skolappar:** [skolappar.org/app/tangram](https://www.skolappar.org/app/tangram) · öppen källkod (MIT)

## Läroplanen

Tangram är gjord efter svensk läroplan (Lgr22) men är ännu inte kopplad till ett visst centralt innehåll på Skolappar.

## Om Skolappar

Tangram är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Tangram körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Regler (så som appen spelar dem)

- Sju bitar: två stora trianglar, en mellanstor, två små, en kvadrat, en parallellogram. Alla ska användas
  och de får inte överlappa.
- Dra en bit till figuren; den fästs när ett hörn hamnar nära ett hörn i figuren eller en annan bit.
- Tryck på en bit eller på **Vrid**: ett åttondels varv (45°). **Vänd**: spegelvänd.
- Klart när bitarna täcker figuren (en rasterkontroll av ytan, med liten tolerans för det som saknas,
  sticker ut eller överlappar). Varje lösning som täcker figuren godkänns, inte bara den sparade.
- Med linjer (bitarnas platser syns) eller utan linjer (bara konturen).
- ”Lär dig”: fyra steg – dra (Sköldpadda), vrida (Båt), vända (Gran), alla sju (Kvadrat).
- Ingen motståndare. Frågetecknet: Kotten visar först var en bit ska ligga, andra gången lägger den biten.

Mått: den lilla triangeln har kateterna 1, så hela kvadraten har sidan 2√2 och arean 8. Bitarnas
vridning är 45° · k efter en eventuell spegling. De 13 konvexa formerna hittades med en sökning över
alla konvexa polygoner av rätt area i halvenhetsgittret och en lösare som lägger bitarna (Wang och
Hsiung visade 1942 att det är exakt 13).

## Testkrok

```js
__tg.figures()                    // figurernas namn i ordning
__tg.start(i, linjer)             // figur i (0–22), med eller utan linjer
__tg.lesson(i)                    // lektionssteg i (0–3)
__tg.place(i, k, flip, dx, dy)    // lägg bit i med vridning k, spegling, läge i figurens koordinater; true när klar
__tg.hint()                       // Kottens tips (visa, sedan lägga)
__tg.solve()                      // tips tills figuren är klar
__tg.turn(i), __tg.flip(i)        // vrid / vänd bit i
__tg.screenOf(i), __tg.screenTarget(i)  // skärmpunkter för ett riktigt drag med musen
__tg.next()                       // knappen ”Nästa”
__tg.state()                      // { figure, name, solved, lesson, lines, pieces, filled, done, text, errs }
```

## AI

Texten, figurerna och Kottens tips skrevs med AI när spelet byggdes och ligger färdiga i appen. Inget
skickas till någon AI när barnet spelar, inget barns data lämnar enheten och barnet kan därför aldrig
få ett oväntat svar.

## Drift

Statisk sida. `Dockerfile` + `deploy/nginx.conf` (nginx på port 8080) som de andra apparna.
Adress när den publiceras: https://tangram.skolappar.org/

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
