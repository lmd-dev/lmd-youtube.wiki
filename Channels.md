# Channels

Channels manager used to list YouTube channels from query.

## Methods

### list(query: ChannelQueryProperties): Channel[]

Returns an array of YouTube channels matching with the query properties

**ChannelQueryProperties attributs**
> part [optional]
> - Specifies a comma-separated list of one or more channel resource properties that the API response will include.
> - Possible values: "snippet"

> forUsername [optional]
> - Specifies a YouTube username, thereby requesting the channel associated with that username.