If you encounter errors like: `"Couldn't find quality: chunked"` you might have to use your own client-id from your browser while viewing the Twitch VOD.

## Getting a client id
* Open any twitch video
* Open the browser debugger with f12
* Reload the page
* Go to the network tab
* Search/filter for "api comments"
* Click on any of requests with GET
* Scroll down to the request headers
* Select client-id  

![](https://i.imgur.com/VDTi6j1.png)

## Using a client id

* Add `-vod="your-vod-number"` as normal
* Add `-client-id="your-client-id"` afterwards

The default client id is `aokchnui2n8q38g0vezl9hq6htzy4c`, and would be called in concat as `-client-id="aokchnui2n8q38g0vezl9hq6htzy4c"`.
