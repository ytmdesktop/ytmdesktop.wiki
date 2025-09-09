# A more friendly documentation site is available [here](https://ytmdesktop.github.io/developer/companion-server/getting-started.html)

# Companion Server API v1
This documentation applies to version 2.0.0 and higher of YouTube Music Desktop App.

The API is accessible at `http://localhost:9863/api/v1`.

***

## Metadata
There is a public endpoint that does not require [Authentication](#authentication) and provides data about the application and available API versions. This endpoint must not be prefixed with `/api/v{VERSION}`.

### GET /metadata
Returns metadata about the application and its available API versions. You can use this to quickly determine what API versions are available in the application.

Response Body
```js
{
  "apiVersions": [
    "v1"
  ]
}
```

## Authentication
The Companion Server API requires authentication and any clients wishing to interact with it must authenticate with it. To get started with authentication you must [request a code](#post-authrequestcode) which will later be [exchanged for a token](#post-authrequest).

Tokens are bound to the `appId` that is provided at authentication and requesting another token with the same `appId` will overwrite the current valid token with a new one.

To make an authenticated request pass an `Authorization` header with the value of a valid token.

### Authentication Flowchart
```mermaid
flowchart LR
A[Request Code] -->B[Request Token with Code]
    B --> C{User Prompt}
    C -->|Allow| D(Token Provided)
    C -->|Deny| E(No Token Provided)
```

# Routes
Every route for the Companion Server is ratelimited. Unauthenticated requests may share a ratelimit while authenticated ones have their own ratelimits. These ratelimits are put in place to slow clients down or prevent extensive usage of a route where it could be expensive or an alternative is preferred. Follow the x-ratelimit-* headers to prevent making unnecessary requests.

## Authentication Routes
### POST /auth/requestcode
Requests a code to exchange for a valid token.

Request Body
- `appId`: Must be all lowercase with only alphanumeric characters, no spaces and between 2 and 32 characters
- `appName`: Must be between 2 and 48 characters
- `appVersion`: Must be semantic versioning compatible

```js
{
  "appId": String,
  "appName": String,
  "appVersion": String
}
```

Response Body
- `code`: The code you will use when requesting a token

```js
{
  "code": String
}
```
***
### POST /auth/request
> :warning: User interaction is required for this request and will time out after 30 seconds. That means this request may take up to 30 seconds to respond.

Exchanges a code for a valid token.

Request Body
- `appId`: Use the same appId provided when requesting the code
- `code`: Use the code given to you when you requested one

```js
{
  "appId": String,
  "code": String
}
```

Response Body
- `token`: This is your token unique to your appId to communicate with the Companion Server

```js
{
  "token": "ea845423977fcbe9535547db2c09134b5087c352..."
}
```

## Player State & Control Routes
### GET /state
Returns the current state of the player.

Response Body
```js
{
  "player": {
    "trackState": -1 | 0 | 1 | 2, // -1 Unknown, 0 Paused, 1 Playing, 2 Buffering
    "videoProgress": Number,
    "volume": Number,
    "adPlaying": Boolean, // While true, the state reflects the current song that is being disrupted by an ad. Ad metadata is never provided
    "queue": {
      "autoplay": Boolean,
      "items": [
        {
          "thumbnails": [
            {
              "url": String,
              "width": Number,
              "height": Number
            }
          ],
          "title": String,
          "author": String,
          "duration": String,
          "selected": Boolean,
          "videoId": String,
          "counterparts": Array | null // Repeats the items object within itself for the counterparts of this video
        }
      ],
      "automixItems": ref items, // Same type as queue.items (used for autoplay items after normal queue items)
      "isGenerating": Boolean,
      "isInfinite": Boolean,
      "repeatMode": -1 | 0 | 1 | 2, // -1 Unknown, 0 None, 1 All, 2 One
      "selectedItemIndex": Number
    } | null,
  },
  "video": {
    "author": String,
    "channelId": String,
    "title": String,
    "album": String | null, // album can be missing from songs
    "albumId": String | null, // albumId can be missing from songs
    "likeStatus": (-1 | 0 | 1 | 2) | null, // -1 Unknown, 0 Dislike, 1 Indifferent, 2 Like
    "thumbnails": [
      {
        "url": String,
        "width": Number,
        "height": Number
      }
    ],
    "durationSeconds": Number,
    "id": String,
    // Properties below were introduced in version >= 2.0.6
    "isLive": Boolean | undefined,
    "videoType": (-1 | 0 | 1 | 2 | 3) | undefined, // -1 Unknown, 0 Audio, 1 Video, 2 Uploaded, 3 Podcast
    "metadataFilled": Boolean | undefined // Indicates that the album, title, thumbnails, and other metadata for this song is filled completely. YTM initially fills this data with possibly incomplete data and this property becomes true when the data is now filled and accurate.
  } | null,
  "playlistId": String // This property could be an ephemeral radio queue, an album, a single song album, a users playlist. It can also change from song to song within a queue.
}
```
***
### GET /playlists
> :warning: This request can take up to 30 seconds to complete.

Returns the users playlists from YouTube Music.

Response Body
```js
[
  {
    "id": String,
    "title": String
  }
]
```
***
### POST /command
Controls the player

Request Body (`playPause`)
```js
{
  "command": "playPause"
}
```
Request Body (`play`)
```js
{
  "command": "play"
}
```
Request Body (`pause`)
```js
{
  "command": "pause"
}
```
Request Body (`volumeUp`)
```js
{
  "command": "volumeUp"
}
```
Request Body (`volumeDown`)
```js
{
  "command": "volumeDown"
}
```
Request Body (`setVolume`)
```js
{
  "command": "setVolume",
  "data": Number // Between 0 and 100
}
```
Request Body (`mute`)
```js
{
  "command": "mute"
}
```
Request Body (`unmute`)
```js
{
  "command": "unmute"
}
```
Request Body (`seekTo`)
```js
{
  "command": "seekTo",
  "data": Number // Between 0 and state.video.durationSeconds
}
```
Request Body (`next`)
```js
{
  "command": "next"
}
```
Request Body (`previous`)
```js
{
  "command": "previous"
}
```
Request Body (`repeatMode`)
```js
{
  "command": "repeatMode",
  "data": 0 | 1 | 2 // 0 None, 1 All, 2 One
}
```
Request Body (`shuffle`)
```js
{
  "command": "shuffle"
}
```
Request Body (`playQueueIndex`)
```js
{
  "command": "playQueueIndex",
  "data": Number // Between 0 and Array.concat(queue.items, queue.automixItems) length
}
```
Request Body (`toggleLike`)
```js
{
  "command": "toggleLike"
}
```
Request Body (`toggleDislike`)
```js
{
  "command": "toggleDislike"
}
```
Request Body (`changeVideo`)
> ⚠️ One of videoId, playlistId, or both MUST be in the request or it will fail
```js
{
  "command": "changeVideo",
  "data": {
    "videoId": String | null,
    "playlistId": String | null
  }
}
```

# Socket.IO
A Socket.IO server is provided for real time updates to the state and is the preferred method of receiving state updates. The REST API has ratelimits to discourage querying it for real time state purposes.

The Socket.IO server is accessible via `/api/v1/realtime`.

## Connecting
To connect successfully to this Socket.IO server you must use the IPv4 address* and specify websocket only transport in your client. You must also specify your authorization token in the client config
```js
{
  // ...config
  "transports": ["websocket"],
  "auth": {
    "token": "YOUR_TOKEN"
  }
  // ...config
}
```

_* Some operating systems, such as Windows, may use an IPv6 address for `localhost`. This would result in a connection failure as the server is not listening on the IPv6 address._

## Events
### state-update
Sent anytime the internal state store is updated.

Event Arguments
- `state`: Object (Refer to the Response Body of [GET /state](#get-state))

### playlist-created
Sent anytime a playlist is created by the user.

Event Arguments
- `playlist`:
```js
{
  "id": String,
  "title": String
}
```


### playlist-deleted
Sent anytime a playlist is deleted by the user.

Event Arguments
- `playlistId`: string