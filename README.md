# 🛰️ Retro Future Bulgaria — България, която не се случи

[![Open the atlas](https://img.shields.io/badge/Live%20Demo-Open%20the%20Atlas-0e766e?style=for-the-badge)](https://retro-future-bulgaria.netlify.app/)

**An interactive atlas of alternative Bulgarian history.** Pick one of twelve historical turning points and follow what a different outcome might have changed on the map, in the cities and in everyday life.

> **На български.** „България, която не се случи“ е интерактивен атлас с дванайсет исторически разклонения. Всяка линия тръгва от едно „Ами ако?“. Десет експозиции продължават през градовете, последствията, ежедневието и досиетата на възможния свят.

[Start with San Stefano, 1878](https://retro-future-bulgaria.netlify.app/#/ako/san-stefano) · [Open the Vidin–Kavala night train dossier](https://retro-future-bulgaria.netlify.app/#/dosie/d-1878-01/san-stefano)

## Explore an exhibition

- **Animated maps.** Play the transition or scrub it by hand to see how borders, routes or place names could change.
- **The seam (Шевът).** Drag the divider across city maps and everyday scenes to compare historical and imagined versions. Select city pins to read both accounts for a specific place.
- **Consequences over time.** Select a year to compare what happened with possible outcomes. Some years offer several scenarios, and others show where the timelines might converge.
- **Dossiers.** Open a folder and turn over fictional documents to read their historical parallels. The 1878 exhibition includes a ticket, timetable and conductor’s diary for a night train imagined in 1936.

The Bulgarian interface labels historical facts as **Факт**, the point of divergence as **Разклонение**, plausible scenarios as **Хипотеза**, and fictional scenes or documents as **Измислица**. The maps are stylized and approximate.

## Twelve turning points

Ten exhibitions are open. The 1876 and 1915 previews include the historical premise and map animation. Their city, consequences and everyday-life sections are still in preparation.

| Year | What if? | Exhibition |
| --- | --- | --- |
| [681](https://retro-future-bulgaria.netlify.app/#/ako/step) | What if Asparuh had stayed north of the Danube? | Open |
| [864](https://retro-future-bulgaria.netlify.app/#/ako/rim) | What if Boris I had chosen Rome? | Open |
| [1018](https://retro-future-bulgaria.netlify.app/#/ako/vizantia) | What if Byzantium had failed to defeat Bulgaria? | Open |
| [1393](https://retro-future-bulgaria.netlify.app/#/ako/tarnovo) | What if Tarnovo had withstood the siege? | Open |
| [1876](https://retro-future-bulgaria.netlify.app/#/ako/april) | What if the April Uprising had succeeded? | Preview |
| [1878](https://retro-future-bulgaria.netlify.app/#/ako/san-stefano) | What if San Stefano Bulgaria had survived? | Open |
| [1912](https://retro-future-bulgaria.netlify.app/#/ako/tsarigrad) | What if the army had entered Constantinople? | Open |
| [1915](https://retro-future-bulgaria.netlify.app/#/ako/voina) | What if Bulgaria had joined the Entente? | Preview |
| [1943](https://retro-future-bulgaria.netlify.app/#/ako/boris) | What if Tsar Boris III had survived? | Open |
| [1944](https://retro-future-bulgaria.netlify.app/#/ako/tsarstvo) | What if the Fatherland Front had failed to take power? | Open |
| [1945](https://retro-future-bulgaria.netlify.app/#/ako/germania) | What if the Axis had won World War II? | Open |
| [1973](https://retro-future-bulgaria.netlify.app/#/ako/republika) | What if Bulgaria had become a Soviet republic? | Open |

## Run locally

The current atlas is a static HTML, CSS and vanilla JavaScript prototype. [`index.html`](index.html) contains the interface, exhibition data, maps and routing. It can be opened directly in a browser. Vite provides the development server and static production build.

```bash
git clone https://github.com/s-badev/retro-future-bulgaria.git
cd retro-future-bulgaria
npm ci
npm run dev
```

Run `npm run build` to produce `dist/`, then `npm run preview` to preview it locally.

The atlas uses built-in SVG scenes for image slots whose WebP artwork is pending. The previous city dossier explorer is preserved at [`legacy/index.legacy.html`](legacy/index.legacy.html) with its code in [`src/`](src/).

---

**Author** · [Stefan Badev](https://github.com/s-badev)
