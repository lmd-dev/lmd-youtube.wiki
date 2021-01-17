# Channels

Channels manager used to list YouTube channels from query.

## Properties

> **cache: Channel[]** <br>
> Array of loaded channels from the last call of list function.

## Methods

### list(query: ChannelQueryProperties): Channel[]

Returns an array of YouTube channels matching with the query properties

**ChannelQueryProperties attributs**
> **forUsername [required if "id" attribut is not defined]**
> - Specifies a YouTube username, thereby requesting the channel associated with that username.

> **id [required if "forUsername" attribut is not defined]**
> - Specifies a comma-separated list of the YouTube channel ID(s) for the resource(s) that are being retrieved. 

> part [optional]
> - Specifies a comma-separated list of one or more channel resource properties that the API response will include.
> - Possible values: "snippet"

> maxResults [optional]
> - Specifies the maximum number of items that should be returned in the result set. Acceptable values are 0 to 50, inclusive.