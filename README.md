# Columbia County Public Transportation GTFS

GTFS feed for [Columbia County Public Transportation](https://publictransportation.columbiacountyny.com/) in New York:

- Hudson-Greenport Shopping Shuttle
- Hudson-Albany Commuter Shuttle
- Chatham-Hudson Bus Route
- Monday Philmont-Greenport Bus
- Wednesday Ancramdale-Greenport Bus
- Thursday Livingston-Greenport Bus

The feed is `columbia_county_gtfs.zip`, published at:

```
https://raw.githubusercontent.com/columbia-county-ny-transit/gtfs-generator/main/columbia_county_gtfs.zip
```

Apps and live trackers download it from that URL, so keep the file name and location.

## How to edit the feed

You need write access to this repository. If GitHub asks you to fork it, stop and ask a maintainer for access instead.

1. Open the current feed in the editor: [edit.gtfs.zone](https://edit.gtfs.zone/#load=https://raw.githubusercontent.com/columbia-county-ny-transit/gtfs-generator/main/columbia_county_gtfs.zip)
2. Make your changes, then export the feed. Your browser downloads a ZIP file.
3. Rename the downloaded file to exactly `columbia_county_gtfs.zip` (underscores, not dashes). The editor may name it something else, such as `columbia-county_gtfs.zip`, and a file with any other name is ignored by apps and the website.
4. Go to https://github.com/columbia-county-ny-transit/gtfs-generator and click **Add file**, then **Upload files**.
5. Drag `columbia_county_gtfs.zip` onto the page. It replaces the existing file because the name is the same.
6. Under **Commit changes**, write a short description of what you changed (for example "Change operator to First Student").
7. Choose **Commit directly to the `main` branch** and click **Commit changes**.
8. Open the **Actions** tab. Within a few minutes "Validate GTFS" and "Deploy site to Pages" should both show a green check. A red X on "Validate GTFS" means the feed has an error: open the run to see it, fix it in the editor and upload again.

If you would rather have someone review the change first, choose **Create a new branch for this commit and start a pull request** in step 7. The pull request's "Files changed" tab should list only `columbia_county_gtfs.zip`.

Every change to the ZIP is checked by the [MobilityData GTFS validator](https://github.com/MobilityData/gtfs-validator). The result is in the repository's Actions tab, and the run fails if the feed has errors.

## Website

The site at https://columbia-county-ny-transit.github.io/gtfs-generator/ is built from `columbia_county_gtfs.zip` with [Astro](https://astro.build) and [Pico CSS](https://picocss.com), and redeploys on every push to `main`.

- From the feed: routes, colors, descriptions, timetables, approximate times (`timepoint=0`), fares, holidays (dates removed from every service in `calendar_dates.txt`, named with [date-holidays](https://github.com/commenthol/date-holidays)), the agency phone and email, operators and their mailing addresses (`attributions.txt`, with the non-standard `attribution_address` column, lines separated by `; `) and the route maps (`shapes.txt`)
- Live data: service alerts, bus locations and delays come from https://rt.gtfs.zone/columbia-county/ (GTFS Realtime). To post a notice on the site, publish a service alert there
- Other text: the home page is `src/pages/index.astro`, the header and footer (Title VI, Transportation Plan) are `src/layouts/Base.astro`, per-route rider notes are `src/lib/notes.js` and the passenger policies page is `src/pages/passenger-policies.astro`

### Printable brochure

`pnpm build` also prints `dist/brochure.pdf`: three trifolds (Shopping Shuttle; Albany Commuter and Chatham-Hudson; Monday, Wednesday and Thursday buses), each two letter-size landscape pages for double-sided printing. It uses the same feed data as the site. While `pnpm start` is running, the PDF is rendered on request at `/gtfs-generator/brochure.pdf` (this takes a few seconds). The layout is `src/pages/brochure.astro`, `src/components/brochure/` and `src/styles/brochure.css`. `pnpm brochure` reprints it from an existing build.

It is printed with headless Chrome via puppeteer-core. If Chrome isn't found, set `CHROME_PATH`. The maps load tiles from OpenFreeMap, so the build needs network access. The build warns when a panel's content doesn't fit.

Local development needs pnpm 10.14 or newer. pnpm downloads the Node version set in `package.json` (`devEngines`) on install:

```sh
pnpm install
pnpm start
```

## Fares

Fares use GTFS Fares v2. They follow the 2022 rate sheet (Ed. 1/12/22) unless noted:

- Shopping Shuttle: $1.00 each ride
- Albany Commuter: cash fares between Hudson, Greenport, Columbiaville, Kinderhook, Valatie and Albany. Each stop belongs to one of those areas in `stop_areas.txt`. Stottville and Schodack are not on the rate sheet and have no fare.
- Chatham-Hudson: $1.00 per boarding since April 1, 2026 (from the June 2025 brochure)
- Monday, Wednesday and Thursday buses: $2.00 each way ("Southern County and Philmont Bus Route Fares"). The rate sheet does not name the Thursday bus; it is assumed to be the same.

The 10-trip commuter tickets (Hudson $40, Columbiaville $38, Kinderhook $36 to Albany) are not in the feed.

## Approximations

The Monday, Wednesday and Thursday buses come from "County Bus Routes" on the county website. Times marked `timepoint=0` are estimates from OpenStreetMap drive times (OSRM).

- Monday: all listed times are used. The second "10:20AM - Aldies" (right after CVS/Walgreens at 10:15) looks like a duplicate and is left out. The "City of Hudson Loop" is modelled as Columbia St west to Front St, then Warren St east to 7th St. CVS/Walgreens uses the Fairview Plaza stop. No Price Chopper could be found in Hudson or Greenport, so the "Price Chopper" stop uses the Plaza Diner stop buswhere has at that point in the route.
- Wednesday: the Ancramdale, Route 22 and Farm Rd pickups come from buswhere's stop locations. The "8:45 to 10:30 drop at Greenport area stores" window is modelled as drop-off only stops at Fairview Plaza, ShopRite and Walmart, timed by drive time from Farm Rd. The 1:15 PM return picks up at Walmart, ShopRite and Fairview Plaza and drops off at the morning stops. Downtown Hillsdale (Routes 22 & 23) is not in the schedule; it is added after Farm Rd with an estimated time, since buswhere's Copake route runs through it on the way to Greenport.
- Thursday: Livingston Trailer Park is taken to be Livingston Mobile Home Park, 649 County Route 19. Dutch Village is at 440 Route 66. Whittiers (S/R 66) is left out because its location is unknown. The 10:50 return to Greenport Manor also serves Dutch Village.
- Wednesday and Thursday 10:30 Hudson loop: Hudson AMTRAK, Providence Hall (N 2nd & Columbia), Warren St, Green St, then Fairview Plaza ("Route 9 malls" and the Wednesday lunch stop).
- Holidays: all service is removed on US federal holidays and Easter. Bus GPS showed no service on Columbus Day (October 12, 2026) or Thanksgiving (November 26, 2026).

## Sources

- Shopping Shuttle: brochure effective March 9, 2023
- Hudson-Albany Commuter Shuttle: brochure effective May 20, 2019. Southbound in Hudson, the feed uses the N 7th & Columbia and N 3rd & Columbia stops; the brochure lists 7th & Warren and 3rd & Warren. Bus GPS from October 2026 has the C (AM) southbound running 5 to 13 minutes early and the B (PM) southbound 7 to 10 minutes late; the feed keeps the published times.
- Chatham-Hudson: brochure effective June 2025. 5th & Warren and Columbia Memorial Health are not in the brochure, so their times are estimated (`timepoint=0`).

## Contact

Columbia County Public Transportation:

- Phone: 518-672-4901
- Website: [https://publictransportation.columbiacountyny.com](https://publictransportation.columbiacountyny.com)
