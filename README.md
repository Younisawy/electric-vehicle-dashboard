# Electric Vehicle Dashboard: Tableau

A portfolio project on electric vehicles registered in Washington State. I built a one-page dashboard in Tableau from the public Electric Vehicle Population dataset and published it on Tableau Public.

![Electric vehicle dashboard](dashboard.png)

**Published dashboard:** https://public.tableau.com/app/profile/younis.mohammed/viz/ElectricVehicle_17980607683000/EVAnalysis

## Dataset

The data is the Electric Vehicle Population Data from the Washington State Department of Licensing, published on data.wa.gov and listed on data.gov:

https://catalog.data.gov/dataset/electric-vehicle-population-data

It lists the battery electric (BEV) and plug-in hybrid (PHEV) vehicles currently registered in the state: **130,443 rows**, one row per vehicle, with make, model year, vehicle type, county, city and postcode.

## What the dashboard shows

| Sheet | What it shows |
|---|---|
| Vehicle type | Donut: battery electric against plug-in hybrid |
| Make & model | Top makes by number of vehicles |
| Top 10 counties | Counties with the most registrations |
| Map | Registrations by postcode across Washington |
| Vehicle year | Registrations by model year, split by EV type |

The **Car Make** parameter on the right filters every sheet to one make. Leave it on All to see the whole state.

## Questions and findings

### 1. Which makes dominate?

| Make | Vehicles |
|---|---|
| Tesla | 59,485 |
| Nissan | 13,007 |
| Chevrolet | 11,231 |
| Ford | 6,720 |
| BMW | 5,682 |
| Kia | 5,245 |
| Toyota | 4,748 |
| Volkswagen | 3,424 |
| Volvo | 3,105 |
| Audi | 2,615 |

Tesla is 59,485 of the 130,443 vehicles, about 46%. The next two, Nissan and Chevrolet, are far behind at 13,007 and 11,231.

### 2. Which counties have the most?

| County | Vehicles |
|---|---|
| King | 68,477 |
| Snohomish | 14,651 |
| Pierce | 10,019 |
| Clark | 7,693 |
| Thurston | 4,694 |
| Kitsap | 4,344 |
| Whatcom | 3,223 |
| Spokane | 3,212 |
| Benton | 1,644 |
| Skagit | 1,461 |

King County holds 68,477 vehicles, about 52% of the state total, and more than the next four counties put together.

### 3. Battery electric or plug-in hybrid?

Battery electric vehicles are the larger part of the donut; plug-in hybrids are the smaller part.

### 4. How has adoption changed by model year?

The year chart is almost flat up to 2019, climbs sharply from 2020, and peaks in 2022. The newest model year in the data is 2023.

### 5. Where are the vehicles registered?

The map plots registrations by postcode. Most of them sit around Seattle and Puget Sound, with smaller clusters around Spokane and in the south near Vancouver.

## Data caveats

- This is a snapshot of vehicles **currently registered**, not sales per year.
- Model year is the vehicle's model year, not the year it was registered, so the year chart shows the age of the fleet rather than when each car was bought.
- One row is one vehicle, so a household with two electric cars counts twice.
- The map uses postcode only, so every vehicle in the same postcode lands on the same point.

## Repository structure

```
.
├── README.md
├── Electric-Vehicle-Dashboard.twbx   # packaged Tableau workbook, data extract included
├── dashboard.png                     # the dashboard as an image
└── dashboard.pdf                     # the dashboard as a one-page PDF
```

## Tools

Tableau Public (desktop) for the dashboard. No code in this project.
