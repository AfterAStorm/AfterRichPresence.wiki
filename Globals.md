# Lua Globals

### presence
Table

`details` - The details part of the presence

`state` - The state part of the presence

`largeImage` - The large image **url** or **asset**

`largeText` - The large image tooltip

`smallImage` - The small image **url** or **asset**

`smallText` - The small image tooltip

`timestampStart` - The start timestamp (ex: `presence.timestampStart = os.time()`)

`timestampEnd` - The end timestamp

> The table starts with these values as nil
***
### media
Table

`state` - The state of the current playing media, either `Playing`, `Paused`, or `Stopped`

`title` - The title (or name) of the media

`artist` - The artist of the media

`position` - The current position in the media (in seconds)

`length` - The current length of the media (in seconds)

> Can be nil if trigger isn't MediaUpdated

> It gathers this information from WinRT media controls