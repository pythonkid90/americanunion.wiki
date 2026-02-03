# Changelog

## Jan 14, 2026 - v0.4.0
- Added functionality to edit names of entities by converting to an index-based rather than name-based ID system, resulting in much code and JSON refactoring
- Manually added Gametopia to stats list and map as new row creation is not ready yet
- Fixed all known bugs, specifically concerning formatting issues after saving an edit to the nation stats table

## Jan 7, 2026 - v0.3.1
- Realized that pushing the last update resulted in Railway Volume data being reset because apparently I needed to put /app/data rather than /data in Railway, so manual change of the stats.json to fix it.
- Added Back4App idea to README

## Jan 7, 2026 - v0.3.0
- Completely overhauled and colorized the homepage into a final-ish state
- Added AUT/DGD editor, but with no saving yet
- Added global wealth/population to nation stats
- Added more stuff to .gitignore
- Added some more plans in README and updated description

## Dec 30, 2025 - v0.2.1
- Made it so that the data folder is created if it doesn't already exist so that the volume can actually have its correct folder.

## Dec 30, 2025 - v0.2.0
- Added current and planned features to README, completely overhauled the document
- Made visible an unfinished website homepage linking to nation stats, AUTs, and DGDs (the latter two are on Google Docs)
- Added .gitignore so that things such as the venv don't mess with the repo
- Allowed permanent edits to be made to cells on the nation stats table just by clicking on them, excluding the name column and column headers
- Moved data to Railway volumes so it persists (UPDATE: Or so I thought...)

## Dec 28, 2025 - v0.1.2
Removed the Python virtual environment (.venv) to hopefully fix deployment issues on Railway.

## Dec 28, 2025 - v0.1.1
Added README.md and MIT license.

## Dec 28, 2025 - v0.1.0
Initial commit. Has a fully functioning nation stats table that automatically calculates representatives and updates wealth/population every month to a JSON file, in addition to a world map.