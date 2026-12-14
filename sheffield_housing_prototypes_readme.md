# Sheffield home values: two prototypes

**Ben Holden-Waters** (`/bɛn ˈhəʊldən ˈwɔːtəz/` · *BEN HOL-duhn WAW-tuhz*)

This repository holds two working prototypes from my Sheffield house price project. Each is a single web page that opens directly in any browser—nothing to install and no login.

| Prototype | Live link | What it is | Who it's for |
|---|---|---|---|
| **NHS relocation page** | [`nhs-relocation.html`](https://munchubnch.github.io/sheffield-housing-prototypes/nhs-relocation.html) | An interactive guide to where to live, for nurses joining Sheffield's Northern General Hospital | New hires, and employers offering relocation support |
| **Valuation report** | [`valuation-report.html`](https://munchubnch.github.io/sheffield-housing-prototypes/valuation-report.html) | The full valuation report for one home, in the design that came out of user testing | Buyers, sellers, landlords, estate agents and mortgage advisers |

A separate live pilot serves a shorter version of the valuation report for any Sheffield home. It needs an access key, available on request: https://shpm-service-289842102560.europe-west2.run.app

## How to open them

* **In your browser:** Visit the [project landing page](https://munchubnch.github.io/sheffield-housing-prototypes/) or click either live link in the table above (`nhs-relocation.html` or `valuation-report.html`).
* **Locally:** Download either `.html` file from this repository and double-click it (or drag it into Chrome, Edge, Safari or Firefox). Both work best on a laptop or desktop, and both also work on a phone.

The pages store nothing about you, set no cookies and send nothing anywhere. The NHS page needs an internet connection for its map background and fonts. Everything else in both pages works offline.

---

## 1. NHS relocation page (`nhs-relocation.html`)

**Live prototype:** https://munchubnch.github.io/sheffield-housing-prototypes/nhs-relocation.html

**The question it answers:** "Where could I live, with a commute that works for my shifts, at a price I can afford?"

### Try this first

1. On the **Commute map** tab, under **When you travel**, tick your shift start and end times.
2. Choose **How** you'd travel (bus and tram, car or walking) and a time limit **Within** (for example 30 minutes).
3. The map shades every postcode you could reach in that time. Switch **Colour by** to **price** to see what those places cost instead.
4. **Tap anywhere on the map** to see that place's journey times, prices, and how often homes sell there.

### Narrowing it down

Under **Narrow it down to places that suit you** you can filter by:
- **budget**;
- **school catchments** (add the schools you want);
- **recorded crime nearby**;
- **what's close by** (shops, parks, transport);
- **type of home**;
- **relocation claim**, which shows only places where a new home would meet the employer's relocation rule. You can also check one address.

Then use **List the areas** to get a table of the areas where most postcodes fit, with the journey time and middle price for each.

### The other tabs

- **Prices by area:** renting or buying, with your budget, and how many homes sell there each year. There's also a box to see how a home's asking price compares with homes just like it nearby.
- **How renting works:** a plain guide for people new to renting in England.
- **About the data:** where each figure comes from, and how journey times are worked out.
- **Your own tailored search** and **Your own report on a home you're buying** are **previews** of possible paid services. Their buttons don't send anything.

### About the data

- **Sale prices:** HM Land Registry.
- **Journey times:** published bus and tram timetables on an ordinary weekday, including walking, waiting and changing.
- **Catchments:** Sheffield City Council's maps.
- **Crime:** police.uk.
- **Cycle routes:** OpenStreetMap.
- **Rents:** middle asking rents per area, worked out from portal adverts supplied through a PropertyData subscription (seen 23–25 November 2026). They're included here as an example of the rent view.

Prices are what homes actually sold for, with no adjustment for size or condition, so the page is a guide to areas, not a valuation of any one home.

---

## 2. Valuation report prototype (`valuation-report.html`)

**Live prototype:** https://munchubnch.github.io/sheffield-housing-prototypes/valuation-report.html

**The question it answers:** "What is this home worth, how sure are you, and why?"

It shows a real model valuation for one detached house in Dore (S17). The street names and the home's own sale history are generalised so the house can't be identified. All the model's figures are as produced.

### Try this

1. **Choose who you are** at the top: *buying*, *selling*, *letting* or *advising a client*. The report changes to suit. Letting adds the energy-rating rule for new lets. Advising adds a lender's checklist.
2. **Read the top section.** It gives the estimate, the most-likely and wider ranges with a small curve, how sure the model is, and what to look out for when viewing.
3. **Read "Why this figure"** for a breakdown of what pushes the estimate up or down from a typical Sheffield detached house.
4. **Enter an asking price or offer** in the box under the facts. It tells you where that price sits against the range. Tick **Work out stamp duty at this price** to recalculate stamp duty, and use the buttons for a first-time buyer or an additional home.
5. **In "Check these facts", move the condition slider** after a viewing to see your own adjusted figure. The model's estimate stays as it is beside it.
6. **Scroll on** for recent similar sales (scaled to this home's size), schools and catchments, the area at a glance, what the estimate can't know, and the appendix explaining the ranges, with the curve in full.

Rows marked **Coming** are planned additions where we already hold the data, such as road noise, outlook and plot size.

### How it was designed

The report was tested with eight synthetic users, each a separate AI agent with its own persona: a first-time buyer, a family moving for schools, a downsizer, a landlord, an estate agent, a relocating NHS nurse, a mortgage broker and a sceptic of automated valuations. Their feedback drove the redesign. Every line was then edited by hand. The synthetic feedback was treated as hypotheses for real interviews, not as evidence.

---

## About the project

For each Sheffield home, the model gives an estimate and a range. Tested on sales it had never seen, half its figures were within 8% of the sale price, and 80% of sales landed inside its range. Each month every home's value is fingerprinted before its sale happens, then marked against the real price.

The model was built with AI: one model writing the code, a second reviewing all of it before it ran, and every decision made by me. A write-up of the project is available on request.

Data credits: contains HM Land Registry data © Crown copyright and database right 2026, licensed under the Open Government Licence v3.0. Contains energy performance certificate data from the Ministry of Housing, Communities and Local Government, licensed under the Open Government Licence v3.0. Contains Royal Mail data © Royal Mail copyright and database right 2026. Contains OS data © Crown copyright and database right 2026. Map data © OpenStreetMap contributors.