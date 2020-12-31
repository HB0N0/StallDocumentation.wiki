### Functions
- Connect as Master Device (the "DJ")
- Remotely control playback on Masterdevice
- control Volume
- Skip Songs

- Shared Song Queue - everybody can add/delete Songs
- get current playback information

All communication ist handled by the main SocketIO server.

### SocketIO Events

## Master Client to Server

**`playbackchange`**

Should fire every time the Music ist played, paused, skipped or seeked. This event will be Broadcasted to all Devices

Payload:

**NEW:**
```json
{
  "artist": "Planetshakers",
  "artistId": "spotify:????",
  "duration": 244333,
  "track": "Nothing Is Impossible (Featuring Israel Houghton)",
  "trackId": "spotify:track:5uj2wWw0gnNqkVqGNWbGrf",
  "playbackPosition": 195,
  "playState": true,
  "timeSent": 1597925160532,
  "playpauseEn": true,
  "prevskipEn": true,
  "volumechangeEn": false
}
```

**OLD:**
```json
{
  "album": "Nothing Is Impossible",
  "albumId": "spotify:album:7pBFmV7JAHSKbzeXl4ezes",
  "artist": "Planetshakers",
  "duration": 244333,
  "id": "spotify:track:5uj2wWw0gnNqkVqGNWbGrf",
  "length": 244333,
  "playbackPosition": 195,
  "playing": true,
  "playstate": true,
  "position": 195,
  "timeSent": 1597925160532,
  "track": "Nothing Is Impossible (Featuring Israel Houghton)",
}
```


## Client to Server

**`media_control`**

Sends Commands like play / pause / next / previous

Payload:

```json
{
  "action": "[PLAYPAUSE / NEXT / PREVIOUS]",
  "sid": "[SocketId of Master Device]"
}
```


**`volume_change`**

Sends new volume to master Device

Payload:

```json
{
  "volume": "[new Volume in percent]",
  "sid": "[SocketId of Master Device]"
}
```


**`add_queue`**

Adds new Song to Queue.
The mode parameter is optional and controls if the song will be put as next title (prepend) or at the end of the Queue (append). "append" is default mode.
Payload:

```json
{
  "song": "[Spotify song ID]",
  "mode": "[append | prepend]"
}
```


**`delete_queue`**

Removes Song from Queue by Position

Payload:

```json
{
  "position": "Song position in queue",
  "song": "[Spotify song ID - optional]"
}
```



**`move_queue`**

moves track in the queue

Payload:

```json
{
  "from": "Song position in queue",
  "to": "Song destination in queue"
}
```



**`get_queue`**

Requests a complete List of the current Queue from the server
No Payload is needed, the Server will emit a **queue_change** Event to this Client.

Payload:

```json
{}
```



**`request_dj`**

Should be sent from the backend socket (android layer), which will also emit playbackchange.
The Server responds to this client with a **`request_dj_callback`** which has {state: 200} as payload on a successful connect. See below for more information.    
Sample usage:

```javascript
//(default) registers the current socket as the dj
socket.emit('request_dj');
socket.emit('request_dj', 100); 

// unset the current DJ manually, works only from the dj-socket
socket.emit('request_dj', 0);  
```



## Server to Client Broadcasts

**`playbackchange`**

As described before.



**`queue_change`**

This Broadcast contains the current song Queue.

```json
{
  "items": [
    {
      "track": "Nothing Is Impossible (Featuring Israel Houghton)",
      "artist": "Planetshakers",
      "duration": 244333,
      "id": "spotify:track:5uj2wWw0gnNqkVqGNWbGrf"
    }
  ]
}
```

## Server to Master Client Broadcasts

**`add_client_queue`**

The complete song queue will be stored and managed on the Server. Only short period before the current Song ends the Server will inform the Master device about the next song. This enables functionality like reorder, play as next, delete and so on.

```json
{
  "song": "[song_id]"
}
```

After this call, the master User should send an **client_queue_callback** event back to the Server. Because the client may hasn't downloaded this specific song, this track will be skipped and the Server resends the **add_client_queue** event.
The payload of the callback message should look like this:

```json
{
  "song": "[song_id]",
  "added": true,
  "error_code": 200
}
```

The error code should describe the problem to the Server.

Error Codes:
| code  | description                                                          |
|-------|----------------------------------------------------------------------|
| `200` | success, song was added to local queue                               |
| `300` | No Spotify Connection. The Spotify SDK cannot access the Spotify App |
| `404` | Song not found. This track isnt playable on the client               |
| ...   | Other errorcodes can be added if necessary                           |


**`request_dj_callback`**

This event is sent every time something has changed with the current DJ.   
If for example a new client wants to be DJ he becomes a callback with the success (201) of this operation.   
Also if already another device is registered as DJ, the Server sends to this old device the same event with a disconnect (410) paylod.   
If a client reconnects and was DJ the last time he was connected the server sends him a successful (200) request_dj_callback on connect.

```json
{
  "status": "[success_state]"
}
```

| success_state | description                                                                               |
|-------|---------------------------------------------------------------------------------------------------|
| `201` | success, you are the new dj device (first connect)                                                |
| `200` | success, you are the dj device agian (after reconnect)                                            |
| `403` | Forbidden, you have no permission to be dj at this time **not implemented yet!**                  |
| `410` | you aren't the dj anymore, will be emitted to the old client if a new device registers as DJ      |
| ...   | Other errorcodes can be added if necessary                                                        |
