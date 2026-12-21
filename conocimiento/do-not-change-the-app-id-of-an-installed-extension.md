---
bc-version: [all]
domain: upgrade
keywords: [app.json, id, guid, table, data]
technologies: [al]
countries: [w1]
application-area: [all]
---

# Keep the id in app.json stable once the extension is installed

## Description

The runtime uses the app ID to bind the table names contained in the application. When the ID changes, data in the old tables is no longer used. The compiler has nothing to report, because a new GUID is valid.

## Best Practice

Treat `id` as permanent after the first installation that holds data. To rebrand, change `name` or `publisher` and increment `version`; dependent extensions then have to download symbols and recompile.

## Anti Pattern

Generating a new GUID to fix a publishing conflict, or copying a project and publishing it over the original with a different `id`. The tables look empty after the deployment.

Source: [JSON files](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-json-files)
