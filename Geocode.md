
***

_This is the GeocodeProject's Wiki, a software which retrieve the coordinates of a place and its weather._
## Technologies
* **IDE:** NetBeans 8.0.2
* **Language:** Java _(Programming language the program is written in)_
* **Other languages:** XML _(Language used to define response data)_
* **GUI:** JavaFX (Scene Builder 8.0.0)
* **APIs:** Google Geocoding, Open Weather _(APIs used to retrieve info about places and their respective weather)_
* **Other:** HTTP Protocol, XPath 3.0

## Functioning
#### Retriving Coordinates
The program requires the user to insert a location, then the program interfaces itself with the [Geocoding](https://developers.google.com/maps/documentation/geocoding) service and retrieve the respective coordinates (received through a xml file).
#### Retriving Weather
Then the program requests info about weather (as temperature, min/Max, clouds) through [OpenWeather](http://openweathermap.org/api) APIs.
#### Setting Up Proxy
If you are using a proxy, you first have to settin it up in this way:  
Menu -> Preferences -> Proxy  
Then put the Address/Port and press 'Apply'

***

#### Bugs
OpenWeather API returns the same value for both Temperature and min/max.

***

## Diagrams
* [UML](https://raw.githubusercontent.com/5AI-2015-TPI-pollini/progetto-java-xml-pietroventurini/master/Documentation/GeocodeUML.jpg)
* [Use Case Diagram] (https://raw.githubusercontent.com/5AI-2015-TPI-pollini/progetto-java-xml-pietroventurini/master/Documentation/UseCaseDiagram.png)
