Wowza media caching component gives you the abillity to cache media from outside sources.

## MediaCache configuration

**Wowza media cache store**

There are 3 requirments for wowza media caching

1. Wowza VOD edge instance

2. Wowza media cache store

3. Wowza media cache sources(as many as you like)

see instructions for setting them up [here](https://www.wowza.com/forums/content.php?121-How-to-scale-video-on-demand-streaming-with-Media-Cache)

## important

**1. Wowza media cache does not listen to changes on sources content if you changed a content that has already been cached you would have to reset your media cache stores**

**2. If you add a new media cache source you might have to restart your vod edge instance in order to refresh your media cache sources known by the vod app **

