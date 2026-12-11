# Prague Trip — פראג | גברים ונהנים

A polished, mobile-first Prague itinerary for a four-day friends' trip, built as a dependency-free static website.

The interface is written in Hebrew and optimized for iPhone use. It combines the daily schedule, flights, Christmas markets, restaurants, shopping, maps, and flexible alternatives in one place.

## Live trip dates

- **Destination:** Prague, Czech Republic
- **Dates:** December 17–20, 2026
- **Duration:** 4 days

## Features

- Mobile-first, responsive RTL interface
- Four-day itinerary with quick day tabs
- Timeline cards for every activity
- Alternative restaurants, attractions, markets, and shopping choices
- Bottom-sheet option selector instead of native dropdowns
- Google Maps links for relevant locations
- Official website links where available
- Done and Skip controls with trip progress
- Persistent selections and completion status using `localStorage`
- Automatic Today mode during the trip dates
- Subtle transitions and iPhone safe-area support
- No framework, build process, or backend required

## Project structure

```text
praguetrip/
├── index.html    # Complete website: markup, styles, itinerary data, and JavaScript
├── README.md     # Project documentation
└── .gitignore    # Local operating-system files excluded from Git
```

## Run locally

The project can be opened directly in a browser by opening `index.html`.

For a local HTTP preview, run this command from the project directory:

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

## Deploy to Netlify

1. Import this GitHub repository into Netlify.
2. Select the `main` branch.
3. Leave the build command empty.
4. Set the publish directory to the repository root (`.`), if Netlify requests one.
5. Deploy the site.

Every future commit to `main` will trigger a new deployment.

## Deploy with GitHub Pages

1. Open the repository's **Settings**.
2. Go to **Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select `main` and the root directory (`/`).
5. Save.

## Editing the itinerary

The itinerary content is stored in the `itineraryData` array near the bottom of `index.html`.

Each day contains one or more slots, and each slot contains alternative options:

```js
{
  time: "ערב",
  category: "ארוחת ערב",
  type: "food",
  options: [
    {
      title: "Restaurant name",
      desc: "Short description",
      map: "Google Maps search query",
      url: "https://optional-official-website.example"
    }
  ]
}
```

Keep the existing object structure when adding or changing activities so the option selector, maps, and persistent choices continue to work.

## Browser storage

The website saves user choices and progress in the browser's `localStorage`. No personal information is sent to a server.

Clearing browser site data resets all selections and completion statuses.

## Technology

- Semantic HTML5
- Modern CSS
- Vanilla JavaScript
- Google Maps search links
- Google Fonts

## Notes

- Opening hours, reservations, transport schedules, and seasonal market details may change. Verify time-sensitive information before the trip.
- The website is intentionally self-contained so it can be copied, hosted, or imported into other tools easily.

