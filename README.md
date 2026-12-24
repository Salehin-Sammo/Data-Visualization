# Australian migration in charts

Three pages of interactive D3.js charts about who moves to Australia and who moves between its states. A classmate and I made them for a data visualisation unit at Swinburne University of Technology in 2023.

**[Open the demo](https://salehin-sammo.github.io/Data-Visualization/)**

![A map of Australia with Western Australia selected, beside a bar chart of 18 countries led by India, South Africa and the Philippines](docs/map.png)

## What's on each page

**[Map and bar chart](https://salehin-sammo.github.io/Data-Visualization/).** Point at a state and a bar chart shows migration into it from 18 countries. The circles are the capital cities, sized by their own migration.

**[Flow chart and ring charts](https://salehin-sammo.github.io/Data-Visualization/sankey.html).** The bands show net migration between states. Point at one of three bands to open a ring chart for the capital cities. If nothing appears the first time, move off the band and back on. New South Wales to Queensland shows natural increase, South Australia to Victoria shows internal migration and Victoria to Queensland shows overseas migration. A button switches the page to a second set of colours.

![Coloured bands of different widths joining the states, the widest running from New South Wales and Victoria to Queensland](docs/flow.png)

**[Birthplace chart](https://salehin-sammo.github.io/Data-Visualization/try.html).** One wedge for each of the 18 largest overseas birthplaces in June 2016, split by the state people lived in.

<img src="docs/birthplace.png" width="520" alt="A circular chart with 18 wedges. China and India are the longest, each at more than 400,000 people">

## Files

| File | What it does |
|---|---|
| `index.html`, `app.js` | The map and its bar chart |
| `sankey.html`, `sankey.js`, `sankey.css` | The flow chart and its ring charts |
| `try.html` | The birthplace chart |
| `australia.json` | State boundaries |
| `au.csv`, `data.csv` | City and state migration, and people by birthplace |

The data comes from the Australian Bureau of Statistics.

## Run it yourself

The pages load their data files, so they need a local web server. From this folder run:

```bash
python3 -m http.server
```

Then open `http://localhost:8000`. You need an internet connection because D3.js loads from the web.
