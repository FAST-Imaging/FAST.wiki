The Clarius ultrasound module features a ClariusStreamer object which can be used to stream B-mode data in real-time from a [Clarius ultrasound scanner](https://clarius.com/). 

FAST uses the [Clarius listen API](https://clarius.com/research-toolkits/) for streaming, and you need a research license from Clarius to use this API.

In the clarius app, make sure you have enabled static listening port (should be 5828). After this done connect to the clarius probe's wifi hotspot with your machine running FAST. You should then be able to use the clarius streamer in FAST.