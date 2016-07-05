#Web client
part of the ecodistrict design module.

The web client is the user interface of the design module. This module is used to visualize geo information in a case and its variants. It can also be used to show graphs of district wide data.

The second function of the design module is to apply measures to the whole of the district or to selected objects. These measures result in underlying data to be changed and recalculated.

The third function is to show and manipulate properties of selected objects directly.

All information is organised in domains and previews of layers and graphs can be filtered by switching domains on or off to make selection of layers and graphs easier.

From the dashboard, open the menu item "as is". In that screen there is a button "open design module". This starts the design module web application for the selected case. The browser window that opens should resemble the picture below. 

 
![](frontend.png)
 

# Objects and measures

The design module can be used to apply measures to the selected opjects on the map. Choose a method of selection on left side of the screen. Hover over a button to show a hint which button selects what method for selecting objects. The selected objects will show purple on the map.

Afterb selecting objects choose a measure to applied to these objects on the left side of the screen. The list of available measures is matched to the type of the selected objects so only applicable measures show up.

If no objects are selected only measures for the whole of the district are shown.

After applying a measure it shows up in the history on the right side of the screen. All applied measures with their selected objects are listed here. No underlying data is changed at this moment.

To change underlying data for the selected case/variant choose the apply button on the measures history button on the right side of the screen; this will process all listed measures and change object values accoringly at once. Now the design module can be closed and a recalculation can be trigger from the dashboard.

# Other viewing options

On the left side of the interface of the design module there are more options to view underlying data.

Aan de linker kant bevinden zich meer opties om data weer te geven: de basis laag/onderlaag kan aangepast worden: grayscale/street/satellite. Ook kunnen hier alle beschikbare objecten in de database worden weergegeven zoals gebouwen, water, bomen etc. Dit zijn ook de objecten die geselecteerd kunnen worden voor de maatregelen.
Daaronder kunnen domeinen waar interesse voor is aan of uit gezet worden. Deze selectie werkt als een filter en bepaald de details per domein die onder de knop daaronder weergegeven worden.  In die detail previews kunnen informatielagen aan en uit worden gezet op de kaart.

Het groene connectie symbool in de linker bovenhoek kan rood worden als de verbinding met de server wegvalt. Door hier op te klikken wordt geprobeerd opnieuw  te verbinden. 


Uiteindelijk moet er een handleiding komen in de wiki bij het ecodistrict project: https://github.com/ecodistrict/DesignModule/wiki

Om varianten te bekijken klik je in het dashboard op de menu optie “Develop alternatives” waarbij elke variant een knop “Open design module” heeft..

