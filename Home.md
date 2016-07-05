# Design module/data module

The design module now consists of 2 modules

- data module
- design module

They are combined because of similarities in heavy use of the database and case/variant management.  


## Data module

The data module binds the database to the other modules over the IMB network. It also handles the case/variant management in the database, controlled by the dashboard. The second function is data retrieval/updating. For that a dynamic set of queries are executed per request to form a JSON reply with the requested data.


- [JSON request format](https://github.com/ecodistrict/DesignModule/wiki/jsonrequests.md "JSON requests")
- [dynamic query format](https://github.com/ecodistrict/DesignModule/wiki/dynamicqueries.md "dynamic queries")

For debugging data module requests a [debugger]("https://github.com/ecodistrict/DesignModule/blob/master/EcoDistrictDebugger/Win32/Debug/EcodistrictDebugger.exe") is created to show all messages over the IMB framework related to the Ecodistrict project. It is a Windows executable without any dependencies that connects to the default server and logs in a console windows and in a file all JSON string IMB messages on the relevant channels.


## Design module

The design module consists of 4 parts that work together to visualize geo information in a case and its variants. It can also be used to show graphs of district wide data.

[Technical structure](https://github.com/ecodistrict/DesignModule/blob/master/README.md)

The part the user interacts with is the [web client](https://github.com/ecodistrict/DesignModule/blob/master/WebClient.md).


