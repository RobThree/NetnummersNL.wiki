To build your own; follow these steps:

* Take the [main html](https://github.com/RobThree/NetnummersNL/blob/master/index.htm) and put it in a (web) directory (make sure you can view it over `http://`, not `file://` etc.)
* Download a KML file ([this one for example](https://www.acm.nl/download/bestand/netnummers.kml))
* Go to [Google Drive](https://drive.google.com)
    * If you haven't already, make sure you "connect" the Fusion tables app by clicking `New` → `More` → `Connect More apps` → Search for "Fusion tables" → Click the `Connect` button
    * Upload the KML file by clicking `New` → `More` → `Google Fusion tables` → `Choose file` → Select the KML file and click `Open` → `Next` → Make sure the columns are correct (note the column names) → `Next` → `Finish`
    * Next, we need the `Id` of the table. For this click `File` → `About this table` and copy the `Id`
    * We also need to make sure the data is public so click `Share` and select either `Public` or `Anyone with the link`
* Edit the HTML file
    * You need to paste the table `Id` (see previous step) into the `tableId: '…';` line, optionally also change the columnmappings
    * _(Optional)_ Change the autocomplete options object (`acOptions`) to restrict to your desired country and/or change the types to search
    * _(Optional)_ Change the `defaultMapOptions`
    * _(Optional)_ Change `defaultPolygonStyle` and other stuff to tweak it even more to your desires

And you're done! Browse to your page and watch in awe :grin: 