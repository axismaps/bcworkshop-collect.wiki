While it is possible to [connect to PostGIS databases in ArcGIS](http://resources.arcgis.com/en/help/main/10.2/index.html#/A_quick_tour_of_geodatabases_in_PostgreSQL/002p000000pt000000/), QGIS offers better native support. Once we configure the database connection, it is easy to quickly view data directly in the database. In this guide, we will:

1. Configure and save the QGIS database connection
2. Load the collected neighborhoods layer
3. Export that layer to a shapefile

## Configuring the QGIS database connection
Once QGIS is installed and running, open a new project and click the _elephant icon_ to configure your database connection.
![](img/1.png)

Then click **new** to setup a new database connection. (If your connection is already configured, select it from the dropdown and click **connect**).
![](img/2.png)

Configure the connection parameters with the information provided and click **OK**.
![](img/3.png)

The connection is now setup and saved with QGIS. You won't need to do this every time you open QGIS.

## Loading neighborhoods data
Click **Connect** to connect to the database and load all the tables.
![](img/4.png)

The neighborhoods will all be listed under the _public_ schema. Click **public** to expand it then select _neighborhoods_collection_ (the one with type of _Polygon_ and the SRID of _4326_). Then click **Add** to add it to the map.
![](img/5.png)

You'll now see the collected neighborhoods in your QGIS window. You can use the information tool to get more information on each feature.
![](img/6.png)

## Exporting neighborhoods to a shapefile
To export the data from the database to a shapefile, right-click on the layer name in QGIS and go to **Save As...**
![](img/7.png)

Ensure the format is set to _ESRI Shapefile_, give the file a name and choose the appropriate coordinate system (the default is probably best). Then click **OK** to save the data into a shapefile.
![](img/8.png)