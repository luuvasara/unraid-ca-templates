# Notes for developers listing in Community Applications

What we found while listing these plugins in December 2026, with the source of each point.

## Catalog builds

- "Approved apps appear after the next catalog build." (https://ca.unraid.net/submit)
- The time of the last build is `last_updated_timestamp`, in Unix seconds, in https://ca.unraid.net/assets/feed/applicationFeed-lastUpdated.json. The Community Applications plugin checks this file by default (version 2026.11.22, `include/paths.php`).
- https://luuvasara.github.io/unraid-ca-templates/ shows that time in your browser's time zone and checks it again every 5 minutes.
- The whole catalog is https://ca.unraid.net/assets/feed/applicationFeed.json: repositories under `repositories`, apps under `applist`, each app with a `FirstSeen` time.
- Problems the build found in templates are in https://assets.ca.unraid.net/feed/statistics.json under `fixedTemplates`. The Apps tab shows them under Statistics, Template Errors.

## Build cycle

- Each catalog build is also a commit, "Update production appfeed artifacts", in https://github.com/Squidly271/AppFeed. For the two builds whose time we read from `applicationFeed-lastUpdated.json`, the commit came 3 to 4 minutes later.
- From 2 November to 17 December there were 231 such commits. 186 came 10 to 25 minutes after 00, 04, 08, 12, 16 or 20 UTC, so there is probably a build every 4 hours. 85 of those 269 times had no commit, and the longest pause was 66 hours, from 6 to 9 November.
- Of the 14 times at which new plugins first appeared in the catalog since November, 12 were followed by a commit outside the 4-hour times, 11 of them within 12 minutes. Of the 170 times at which only Docker apps appeared, 155 were followed by a 4-hour commit. So an approved plugin probably goes out with a build started for it, while Docker apps wait for the next 4-hour build.
- https://luuvasara.github.io/unraid-ca-templates/ also lists the latest commits and the next 4-hour time.

## Plugins

- "Plugin submissions are always manually reviewed during submission." (https://ca.unraid.net/submit/help/repository-xml)
- Approving the repository did not list its plugins: after approval, our listing repository was in the catalog's `repositories` list with no apps.
- The submission dashboard showed no state for the plugin review.
- In the catalog built on 17 December, plugins were first seen on 7 of the 14 days before it, Docker apps on all 14, which fits plugins being reviewed in batches.
- The status issue the bot opens in the repository says "No plugin approval cases are currently associated with this repository." All 7 such issues we read had that line, also in repositories whose plugins are listed, so the line alone does not mean a plugin is stuck.
- When a plugin did not appear, forum members were sent to the submission support board, https://product.unraid.net/b/community-apps-submission-support (https://forums.unraid.net/topic/38582-plug-in-community-applications/).
- "NOTE: PluginURL must match exactly the URL of the PluginURL in the .plg file" (starter repository, `plugins/example-plugin.xml`, https://github.com/unraid/unraid-community-apps-starter)
- "If the plugin file has the support attribute <Support>...</Support> will be ignored in this file" (same file)

## Repository profile

- The Apps tab shows a "Forum Profile" button for the repository's `profile` value from the catalog, and a separate "Forum" button for `<Forum>` from `ca_profile.xml` (Community Applications 2026.11.22, `skins/Narrow/skin.php`).
- For our listing repository, `profile` was a forum member search for the name of the Unraid account that submitted it. Neither `ca_profile.xml` nor the dashboard's Edit details form has a field for it.
- The Edit details form says: "You can change this to another public repository owned by the same GitHub account."
- For the profile, Forum, WebPage and Icon are recommended fields (https://ca.unraid.net/submit/help/xml-field-reference).

## Policy

From https://forums.unraid.net/topic/87144-ca-application-policies/:

- "All GitHub repositories / dockerHub repositories must have 2 Factor Authentication enabled"
- "Closed source plugins are not accepted into CA"
- "The policies of Community Applications are stricter on plugins than docker applications"
