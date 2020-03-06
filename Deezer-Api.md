# Deezer API usage

[**Source**](https://developers.deezer.com/api)

Unlimited Access, without stress, without identification. Deezer Simple API provides a nice set of services to build up web applications allowing the discovery of Deezer's music catalogue.

Example: 
`curl https://api.deezer.com/chart/tracks`

* Returns a JSON file with all top tracks (can be substituted for **albums artists playlists podcasts**)
  * Returns total size of response, use `total` as key 
* Does not require **API_KEY**