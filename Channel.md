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