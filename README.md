# Business Life

## Play online

[Open Business Life](https://aartificialintelligence710-design.github.io/business-life/) in a modern WebGL browser. Your saves stay in that browser.

The GitHub Pages site serves `index.html` from `main`. The [source archive](business-life-source.zip) contains the editable game code, test scripts, and third-party licenses. To publish an update, edit the source, run `node build.cjs` and `node tests/engine.cjs`, then replace `index.html` with the generated `Business Life.html` and refresh the source archive.

## Play offline

Open **Business Life.html** in a modern WebGL browser with hardware acceleration enabled. The file contains the code, fonts, map, icons and Three.js. It makes no network requests. Keep the game at the same path and in the same browser to retain local saves. A browser can restrict storage for local files or private sessions. Manual saves use a second slot in that browser.

For phones, serve this folder over HTTP on a trusted network, for example with `python -m http.server 8000 --directory play` after copying only the HTML into a folder called `play`. Open the computer's LAN address on port 8000. On some phones, opening a downloaded file launches a preview without WebGL. Keep using one URL so the same save remains available.

## First five minutes

1. Choose **New Life**. Set a name, city, USD or PKR, style, goal and difficulty. The gear on the start screen switches language and graphics.
2. Walk with **WASD**, arrows or the touch stick. Drag to orbit. Tap a street to walk, or pick a destination with **M**. Press **E** or use the yellow button to enter. Inside, use the button again to open services. **Outside** returns to the street.
3. Open the phone with **P** or the gold phone button. A shop shift earns money immediately. A street food cart, tutoring or a small store is possible on a modest budget. **B** opens Ventures. The gold briefcase marker is the job center.
4. In **Ventures**, create a plan and make each decision. A plan stays available while you rest, study or run another business. Orders arrive as the clock advances. Check the unit margin and restock before running out.
5. Menus pause the clock. Returning to the street resumes the selected speed. **Space** pauses or resumes. Choose **Home** to eat or sleep. The night close pays bills and settles the day. **Esc** goes back.
6. Use Sandbox for a large replenishing balance. In Real mode, borrow or work before buying equipment. At negative cash or net worth, the bank offers an optional bankruptcy restart.

## What is modeled

- One authored 3D kit, 12 enterable venues per district, walking, driving, day and night, weather, needs, jobs, course levels and a simulated calendar.
- 46 destinations including an Antarctic station. The world layer uses generalized boundaries. Economic variation uses national data as a rough input. The playable streets are fictional and share a layout.
- 71 operating choices, seven family workflows, one specialty decision per model, and a separate six-instrument paper market. Cash, profit, stock, shipments, ad attribution, reviews, equity and credit interact. The menu offers statistics and a locally downloadable journey card.
- English and a partial Roman Urdu interface. Some business lessons, messages, labels and signs remain English. The mentor uses preset questions and responses.
- The simulation is finite. Some paths share simplified supply chains, delivery, demand and staffing. A franchise adds capacity. Leases, account approvals, licenses, travel documents and the IPO are abstractions. There are no live marketplace integrations, real payments, real investment accounts or external leaderboards.

## Build and test

- Run `node build.cjs` after editing source or data. No package install is needed for building.
- Run `node tests/engine.cjs` to check the economic engine. It simulates operating days for every configured model, alongside specific clock, sale, shipment, receivables, travel and trading assertions.
- With Playwright resolvable from Node and Chrome installed, run `node tests/flow.cjs` for browser integration checks, `node tests/touch.cjs` for simulated touch input and `node tests/view.cjs` to refresh local screenshots. Screen emulation does not establish performance on physical phones.
- The source is split across `src/world.js`, `economy.js`, `ventures.js`, `firm-ui.js`, `travel.js`, `goals.js`, `audio.js`, `ui.js`, `style.css` and `page.html`. The build concatenates classic scripts so the local file works offline.
- Each city row in `data/cities.json` stores name, country code, latitude, longitude, local currency code, standard UTC offset, port flag, greeting and featured product index. `data/business.json` holds the step sequences. Specialty entries are keyed by model name. Each choice row stores title, tip, two labels with costs and the skill index. Additional coefficients live in the engine.

## Sources and estimates

All prices, fees, wages, traveler requirements, exchange rates, taxes, terms, calendars, trading returns and modeled business outcomes are illustrative. The game is for education. Real ventures and investments involve risk. Check current requirements independently.

- World Bank, 2023 [population](https://data.worldbank.org/indicator/SP.POP.TOTL) and [GDP per capita in current US dollars](https://data.worldbank.org/indicator/NY.GDP.PCAP.CD), CC BY 4.0. The build extracts country values from World Bank API responses. The economy scales the ratio of national GDP per person to a reference amount using a capped power function. Local costs are invented.
- [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/) public-domain geography via [world-atlas](https://github.com/topojson/world-atlas). The low-resolution map omits some small territories. Coordinates and time zones are rounded. No daylight-saving changes.
- Background for the fixed currency display assumption is the [State Bank of Pakistan financial stability review](https://www.sbp.org.pk/FSR/2025/Complete%20FSR%202025.pdf). One USD is set to 280 PKR for play.
- Fulfillment and cost concepts draw on [Amazon FBA](https://sell.amazon.com/fulfillment-by-amazon), [fee estimation](https://sell.amazon.com/pricing/estimate), [Shopify dropshipping](https://help.shopify.com/en/manual/compliance/legal/dropshipping), [UPS duties](https://www.ups.com/us/en/shipping/international-shipping/tariffs) and [SBA break-even](https://legacy.sba.gov/business-guide/plan-your-business/calculate-your-startup-costs/break-even-point).
- Additional workflow references include [Airbnb preparation](https://www.airbnb.com/resources/hosting-homes/a/prepare-your-home-for-guests-769), [host fees](https://www.airbnb.com/resources/hosting-homes/a/how-much-does-airbnb-charge-hosts-288), [project deliverables](https://www.upwork.com/resources/project-deliverables), [manufacturing supply chains](https://www.nist.gov/mep/supply-chain), [YouTube monetization](https://support.google.com/youtube/answer/94522?hl=en) and [Investor.gov on stop orders](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-15). Game thresholds are simplified.
- Original procedural scenery, characters and synthesized sound. Three.js, Lucide icons, Fredoka and Nunito are bundled under the licenses in `vendor`. No platform endorses this game.


