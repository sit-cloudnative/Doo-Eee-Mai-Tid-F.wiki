## Get One Video
Get video by id
```
GET /video/{videoId}
```
|Attribute     |Type          |Required      |Description                 |
|--------------|--------------|--------------|----------------------------|
|`videoId`     | Long         | yes          | The unique id of Video     |

### Example response
* Status: 200

```json
{
  "video_id": "8286",
  "video_name": "INT 305  HUMAN COMPUTER INTERACTION G.2",
  "video_description": "",
  "video_duration": "7797",
  "video_date": "2018-08-17 00:00:00",
  "video_starttime": "2018-08-17 13:30:00",
  "video_endtime": "2018-08-17 15:40:00",
  "video_thumbnail": "https://ngelearning.sit.kmutt.ac.th/api/video_image?id=8286",
  "player": {
    "hls_url": "https://ngestreaming.sit.kmutt.ac.th/INT305/2018-08-17_13-30_INT305-CB2301_,SD,HD,.mp4.urlset/master.m3u8?ngetoken=bX1ZHG6AUzwTVZnhoJRZ9g&ngetime=1541794353",
    "spritesheet_frame": "389",
    "spritesheet_file": "https://ngelearning.sit.kmutt.ac.th/api/video_image?id=8286&sprite",
    "subtitle_available": 1,
    "subtitle_file": "https://ngelearning.sit.kmutt.ac.th/api/video_srt?id=8286"
  }
}
```