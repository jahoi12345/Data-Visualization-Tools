# Data Visualization Tools

An interactive visualization comparing the growth and adoption of popular data visualization libraries and business intelligence tools from 2003 to 2025.

**Live Demo:** https://jahoi12345.github.io/Data-Visualization-Tools/

![Preview](https://img.shields.io/badge/Status-Live-brightgreen) ![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)

## Overview

This project provides an elegant, newspaper-inspired dashboard that visualizes:

- **Data Visualization Libraries** — Matplotlib, D3.js, Chart.js, Plotly.js, Seaborn, ggplot2, and more
- **BI Tools** — Tableau, Power BI, Grafana, Looker, Superset, Metabase, and more

The data tracks annual downloads (in millions) for visualization libraries and customer/user counts for BI tools over a 20+ year period.

## Features

- **Interactive Charts** — Powered by Plotly.js with hover tooltips and zoom capabilities
- **Elegant Design** — Parchment-style aesthetic with glassmorphism accents
- **Comprehensive Data** — 11 visualization libraries and 10 BI tools tracked
- **Responsive Layout** — Works on desktop and tablet devices

## Project Structure

```
├── index.html                  # Main interactive dashboard
├── data.py                     # Python script to generate datasets
├── data_viz_libraries_from_release.csv  # Library usage data
├── bi_tools_from_release.csv   # BI tools adoption data
└── README.md
```

## Usage

Visit the [live demo](https://jahoi12345.github.io/Data-Visualization-Tools/) or open `index.html` locally in a modern web browser.

To regenerate the CSV data:

```bash
python data.py
```

## Data Sources

The datasets include historical adoption metrics for:

### Visualization Libraries
| Library | First Tracked | 2025 Downloads (M) |
|---------|--------------|-------------------|
| Matplotlib | 2003 | 410 |
| D3.js | 2011 | 325 |
| Chart.js | 2013 | 280 |
| Seaborn | 2013 | 210 |
| Plotly.js | 2015 | 180 |

### BI Tools
| Tool | First Tracked | 2025 Metric |
|------|--------------|-------------|
| Grafana | 2014 | 1.75M instances |
| Tableau | 2003 | 142K customers |
| Power BI | 2015 | 40M users |
| Superset | 2015 | 80K installs |

## Technologies

- **Frontend**: HTML5, CSS3, JavaScript
- **Charting**: [Plotly.js](https://plotly.com/javascript/)
- **Data Generation**: Python, Pandas

## License

MIT License — feel free to use and modify.

