Welcome to the Ztile_navigation wiki!

Configuration procedure:

Upload the app into your system using report /UI5/UI5_REPOSITORY_LOAD.

The navigation apps works via publishing catalogs. I didn't use groups as this also publishes to the launchpad.

Go to the launchpad designer and create a new catalog, in there create a tile. The important stuff here is the parameter. This tells the navigation app what to show as tiles. In my example below i am showing the tiles from a catalog salesdocuments.

![](http://screencast.com/t/693K2PPu)

Next create the target mapping:
![](http://screencast.com/t/1b45tEHW)

Don't beat me up because i used LPD_CUST. It's been a while since i created this application.

Here is the config for the launchpad in LPD_CUST
![](http://screencast.com/t/byOIcWif)

Now create a group and add your new tile to it. That should be it.
