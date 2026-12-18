# NMMUN 2027 website (redesign concept)

Static website for NMMUN 2027, the 17th Narsee Monjee Model United Nations at SVKM's NMIMS MPSTME, Shirpur (16 and 17 January 2027).

## Pages

- `index.html`: main site with the floating photo tunnel, countdown, delegate-pass timeline, LED delegations globe, committees, leadership, venue, FAQ and contact
- `committee-room.html`: executive board console (roll call, speakers' list, motions, voting, chits, resolutions)
- `crisis-map.html`: live crisis map simulation (fictional scenario)

## Data files

- `land.js`, `borders.js`, `countries.js`: map data generated from Natural Earth via the `world-atlas` package
- `img/`: conference photos and committee crests

## Deploy

No build step. On Vercel, import the repo and deploy with the default "Other" framework preset.

Country details on the globe, committee delegations and the crisis scenario are sample data. The contact form and both tools run only in the visitor's browser.
