### Added

- Each widget can show the tasks of one project or saved filter instead of all your tasks: open the widget's settings
  and choose it under "Tasks from". Existing widgets keep showing all your tasks.
- **New recommended token permission: Projects: Read All.** Your current token keeps working. To choose a project or
  saved filter, create a new token that also has Projects: Read All and use Reconfigure. The tasks themselves are
  still read with Tasks: Read All.
- Setup and the README now give a recommended token with every permission the features use, next to the minimum.
- A tile whose project or filter was deleted or is no longer shared says so.
- Spanish translation. The plugin follows the language set in Macro Deck.
- An "Order" widget setting: Due date (the default, as before) or Priority, which lists overdue tasks first, then from
  Do now down to Low, with tasks without a priority last.

### Changed

- Widgets showing the same project or filter share one request per minute, and a checked task leaves every tile that
  shows it.
- A Vikunja answer "not allowed" (403) is no longer reported as a rejected token.
- The priority dot in read-only widgets now tells every level apart: red for Do now and Urgent, orange for High, yellow
  for Medium, green for Low and gray without a priority. High used to be red and Medium orange.
