### Searching
Loggregate supports a very basic query language. Searches use the form `variable = "value"` and can
be combined using `and` and `or`. For example:
```
steamid = "[U:1:1234]" or name = "Person"
```
Will match log entries where the user's SteamID equals `[U:1:1234]` OR their name matches `Person`.
Loggregate includes some helpers for searching, and more advanced searching can be done on any field
that is saved in Elastic Search by using dot notation.

### Helpers
The following helpers are applied automatically by loggregate.

- 
  #### `server`
  Matches log entries to a specific server, by name.
  ##### Example
  `server = "office_dm"`
- 
  #### `steamid`
  Matches log by user's SteamID, where applicable. Equivalent to `who.steamid`
  ##### Example
  `steamid = "[U:1:1234]"`
- 
  #### `name`
  Matches log by user's name, where applicable. Equivalent to `who.name`
  ##### Example
  `name = "[U:1:1234]"`