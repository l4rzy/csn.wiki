## Welcome to the libcsn wiki!
`libcsn` is a C library to search and get metadata from [chiasenhac.com](chiasenhac.com), which is a (kinda) popular music sharing site, with good embedded metadata and high quality music (That's their claim, I'm not really sure since I'm no music expert)
***
* [Searching](https://github.com/l4rzy/csn/wiki/Details#searching)
* [Fetching song and album info](https://github.com/l4rzy/csn/wiki/Details#fetching-song-and-album-info)
***
### Searching
* Since the new chiasenhac site uses an API to search, returning a data as json format, searching became less painful
```sh
$ curl 'https://chiasenhac.vn/search/real?q=shallow&type=json&rows=1&view_all=true'
```
shall return
```json
[
   {
      "q":"shallow",
      "music":{
         "data":[
            {
               "music_id":1957703,
               "music_title":"Shallow",
               "music_artist":"Lady Gaga; Bradley Cooper",
               "music_bitrate":"1000",
               "music_bitrate_html":"<span class=\"card-text\" style=\"color: red\">Lossless<\/span>",
               "music_link":"https:\/\/us.chiasenhac.vn\/mp3\/us-uk\/us-pop\/shallow~lady-gaga-bradley-cooper~tsvbs76sqq4tk4.html",
               "cat_id":4,
               "music_listen":426204,
               "music_filename":"",
               "music_cover":"https:\/\/data.chiasenhac.com\/data\/cover\/96\/95123.jpg",
               "music_title_url":"shallow~lady-gaga-bradley-cooper",
               "music_downloads":20058
            }
         ],
         "rows":"1",
         "page":1,
         "row_total":42
      },
      "music_playback":{
         "data":[

         ],
         "rows":10,
         "page":1,
         "row_total":0
      },
      "video":{
         "data":[
            {
               "video_id":1966081,
               "video_title":"Shallow",
               "video_artist":"Lady Gaga; Bradley Cooper",
               "video_bitrate":"96",
               "video_link":"https:\/\/mv.chiasenhac.vn\/hd\/video\/us-video\/shallow~lady-gaga-bradley-cooper~vsvbv6rrqq2kaa.html",
               "video_cover":"https:\/\/data.chiasenhac.com\/data\/thumb\/1967\/1966081.jpg",
               "video_listen":null,
               "video_length":"216",
               "video_length_html":"03:36",
               "video_downloads":406,
               "video_title_url":"shallow~lady-gaga-bradley-cooper"
            }
         ],
         "rows":"1",
         "page":1,
         "row_total":2
      },
      "artist":{
         "data":[
            {
               "artist_id":97016,
               "artist_nickname":"Shallow Rivers",
               "artist_link":"\/ca-si\/Shallow-Rivers~Y3NuX2FydGlzdH45NzAxNg==.html",
               "artist_cover":"\/imgs\/no_cover_artist.jpg",
               "artist_avatar":"\/imgs\/no_cover.jpg"
            }
         ],
         "rows":"1",
         "page":1,
         "row_total":3
      },
      "album":{
         "data":[
            {
               "cover_id":52484,
               "music_album":"Shallow Bed",
               "album_link":"\/nghe-album\/Shallow-Bed~Y3NuX2FsYnVtfjUyNDg0.html",
               "album_id":"",
               "album_bitrate":null,
               "album_artist":"Dry The River",
               "album_artist_html":"<a href=\"\/ca-si\/Dry-The-River~Y3NuX2FydGlzdH41NzY2Mg==.html\">Dry The River<\/a>",
               "album_cover":"https:\/\/data.chiasenhac.com\/data\/cover\/53\/52484.jpg"
            }
         ],
         "rows":"1",
         "page":1,
         "row_total":5
      }
   }
]
```

### Fetching song and album info
Currently there's no such api for that, so we have to crawl from the page, there are 2 options:
* The new page, which packs all the information in one page, HTTPS enabled, takes longer to load
* The old page, which splits into several pages, HTTP only, loads faster
