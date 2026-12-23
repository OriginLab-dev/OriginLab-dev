![Pritam Das — CSE Undergraduate | Exploring Software, AI & Cloud Engineering. A laptop on a teal-lit desk.](./assets/workspace.png)

## Hi, I’m Pritam.

I build web and desktop apps. [AirScope](https://airscope-frontend.vercel.app/) helps people compare air quality in Kolkata, Howrah and Asansol. [Linkory Cloud](https://github.com/OriginLab-dev/linkory) helps retail teams track stock and keep selling when the internet goes down.

I’m studying **Computer Science and Engineering at Brainware University** (B.Tech, 2025–2029). I’m learning how to connect React interfaces to Node.js APIs and databases. My goal is to become a **Forward Deployed Engineer** and work directly with the people who use the software I build.

<p><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/still.svg"><img src="./assets/available.svg" width="16" alt=""></picture> <strong>Open to software engineering internships</strong> and opportunities to contribute to open-source projects.</p>

[Email me](mailto:pd743701@gmail.com) · [Try AirScope](https://airscope-frontend.vercel.app/) · [AirScope API](https://github.com/OriginLab-dev/airscope-backend) · [Try Linkory](https://linkory-wmue.onrender.com/)

## Main projects

<p>
<a href="https://github.com/OriginLab-dev/airscope-frontend"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/airscope-dark.svg"><img src="./assets/airscope.svg" width="360" alt="AirScope — I worked on the dashboard and API with AI assistance. The app flags missing readings so a gap in the data never looks like clean air. Next.js · Express · MySQL. Open repository."></picture></a>
<a href="https://github.com/OriginLab-dev/linkory"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/linkory-dark.svg"><img src="./assets/linkory.svg" width="360" alt="Linkory Cloud — Retail teams can ring up sales offline. When the connection returns, Linkory syncs each sale and flags stock changes for review. React · TypeScript · Express · MongoDB. Open repository."></picture></a>
<a href="https://github.com/OriginLab-dev/Unit-Converter"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/unit-converter-dark.svg"><img src="./assets/unit-converter.svg" width="360" alt="Unit Converter — I built this desktop app independently. Temperature needs its own formulas because converting between scales shifts the zero point. Python · CustomTkinter. Open repository."></picture></a>
</p>

### Inside the code

- **[AirScope](https://github.com/OriginLab-dev/airscope-backend/blob/main/aqi.test.js#L18-L25)** · What happens when a sensor misses an hour? In this test, 16 distinct hours give an AQI of 50. Remove one hour and the API calculation returns `null`. Repeating a single reading 24 times also fails the coverage check.
- **[Linkory Cloud](https://github.com/OriginLab-dev/linkory/blob/main/frontend/src/offline-sales.ts#L198-L218)** · What if a sale goes through but the connection drops before the cashier sees the receipt? Linkory retries with the same request ID. The [sales API](https://github.com/OriginLab-dev/linkory/blob/main/backend/src/sales.ts#L54-L58) uses that ID to prevent duplicate invoices. If stock has changed, the cashier can review the cart.
- **[Unit Converter](https://github.com/OriginLab-dev/Unit-Converter/blob/main/Unitconverter.py#L579-L625)** · I used Celsius as an intermediate step for temperature conversions. For example, 32 °F becomes 0 °C, then 273.15 K.
- **[GLB Viewer](https://github.com/OriginLab-dev/glb-viewer)** · I worked with a team on a Windows app for inspecting 3D models. The [file loader](https://github.com/OriginLab-dev/glb-viewer/blob/main/app/site/viewer.js#L170-L190) reads the model locally so it can open offline.
- **[Sudoku Solver](https://github.com/OriginLab-dev/sudoku_solve)** · I wrote a [recursive solver in C](https://github.com/OriginLab-dev/sudoku_solve/blob/main/sudoku/solver.c#L3-L40). It checks a row, column and 3 × 3 box before placing a digit, then clears that cell if the choice leads to a dead end.

## Tools I use

<p>
<img src="./assets/typescript.svg" alt="TypeScript" height="32">
<img src="./assets/javascript.svg" alt="JavaScript" height="32">
<img src="./assets/react.svg" alt="React" height="32">
<img src="./assets/nextjs.svg" alt="Next.js" height="32">
<img src="./assets/nodejs.svg" alt="Node.js" height="32">
<img src="./assets/python.svg" alt="Python" height="32">
<img src="./assets/sql.svg" alt="SQL" height="32">
<img src="./assets/git.svg" alt="Git" height="32">
</p>
