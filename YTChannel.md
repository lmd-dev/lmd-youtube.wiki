# YTChannel

Represents a YouTube channel

## Properties

> **king: string**<br>
> Type of YouTube item: "youtube#channel"

> **id: string**<br>
> YouTube id of the channel

> **title: string**<br>
> Title of the channel<br>
> Require **snippet** value for the **part** attribut of the query 

> **description: string**<br>
> Description of the channel<br>
> Require **snippet** value for the **part** attribut of the query 

> **customUrl: string**<br>
> Custom URL of the channel<br>
> Require **snippet** value for the **part** attribut of the query 

> **publishedAt: Date**<br>
> Creation date of the channel<br>
> Require **snippet** value for the **part** attribut of the query 

> **thumbnails: Object**<br>
> Collection of the channel thumbnail with different sizes<br>
> Require **snippet** value for the **part** attribut of the query 

> **defaultLanguage: string**<br>
> Default language of the channel<br>
> Require **snippet** value for the **part** attribut of the query 

> **country: string**<br>
> Country of the channel<br>
> Require **snippet** value for the **part** attribut of the query 

> **playlists: YTPlaylist**<br>
> Playlists manager of the channel

## Methods

### searchVideos(query: SearchVideoQuery): YTVideo[]

Search for videos of the current channel with extended search options

**ChannelQueryProperties attributs**

> maxResults: number [optional]
> - Specifies the maximum number of items that should be returned in the result set. Acceptable values are 0 to 50, inclusive. If not defined, all videos will be listed

> order: string [optional]
> - Specifies the method that will be used to order resources in the API response. The default value is relevance.
> - Possible values: "date" | "relevance" | "rating" | "title" | "viewCount" 

> part: string [optional]
> - Specifies a comma-separated list of one or more channel resource properties that the API response will include.
> - Possible values: "snippet"

> publishedAfter: Date [optional]
> - Indicates that the API response should only contain resources created at or after the specified time.

> publishedBefore: Date [optional]
> - Indicates that the API response should only contain resources created at or before the specified time.