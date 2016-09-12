Welcome to the Ztile_navigation wiki!

Configuration procedure:

Upload the app into your system using report /UI5/UI5_REPOSITORY_LOAD.

The navigation apps works via publishing catalogs. I didn't use groups as this also publishes to the launchpad.

Go to the launchpad designer and create a new catalog, in there create a tile. The important stuff here is the parameter. This tells the navigation app what to show as tiles. In my example below i am showing the tiles from a catalog salesdocuments.

![](https://github.com/kovboyjder/Ztile_navigation/blob/master/Img/2016-09-12_1001.png)

Next create the target mapping:
![](https://github.com/kovboyjder/Ztile_navigation/blob/master/Img/2016-09-12_1002.png)

Don't beat me up because i used LPD_CUST. It's been a while since i created this application.

Here is the config for the launchpad in LPD_CUST
![](https://github.com/kovboyjder/Ztile_navigation/blob/master/Img/2016-09-12_1002_001.png)

Now create a group and add your new tile to it. That should be it.
