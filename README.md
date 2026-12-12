# Dubbelt och hälften

Dubbelt och hälften is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://kottendubbelt.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/kottendubbelt

> Lyssna på frågan och peka på högen med dubbelt så många eller hälften så många. Inget måste läsas – frågan läses upp på svenska. Tränar dubbelt och hälften, åk 1–3.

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

Lyssna på frågan och peka på högen med dubbelt så många eller hälften så många. Inget måste läsas – frågan läses upp på svenska. Tränar dubbelt och hälften, åk 1–3.

![Dubbelt och hälften](public/kort.png)

**Spela:** https://kottendubbelt.skolappar.org · **På Skolappar:** [skolappar.org/app/kottendubbelt](https://www.skolappar.org/app/kottendubbelt) · öppen källkod (MIT)

## Om appen

Kotten har samlat nötter i trädhuset. Varje runda visar han sin egen hög och frågar med uppläst svenska: ”Kotten har tre nötter. Vilken hög har dubbelt så många?” Barnet pekar på en av tre högar.

Stämmer det lyser högen guld, siffrorna visas under alla tre högar och Kotten säger varför: ”Rätt! Dubbelt så många som tre är sex.” Är det fel händer inget farligt – Kotten funderar, frågan läses om, och efter båda felhögarna lyser den rätta och spelet går vidare.

- Nivå 1: dubbelt så många av 1–3 nötter.
- Nivå 2: hälften så många av 2–8 nötter.
- Nivå 3: blandat, dubbelt av 3–6 och hälften av 4–12.

Felhögarna ligger bara en eller två nötter från rätt svar, så svaret kräver att barnet räknar i stället för att gissa på den största eller minsta högen. Åtta högar per runda, ungefär 3–5 minuter. Prickar och stjärnor visar hur det går och resultatrutan säger hur många av åtta som blev rätt. Högtalarknappen läser om frågan, ljudknappen stänger av både tal och ljud.

Tränar Lgr22 MA.1-3.5.1: ”Proportionella samband, däribland dubbelt och hälften.”

## Läroplanen

Dubbelt och hälften följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Samband och förändring:** Proportionella samband, däribland dubbelt och hälften. (MA.1-3.5.1)

## Om Skolappar

Dubbelt och hälften är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Dubbelt och hälften körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.mjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
