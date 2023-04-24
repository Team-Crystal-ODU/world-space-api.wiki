**Author:** Jeremiah Shelor

## **Introduction**

The World Space REST application programming interface (API) provides various data endpoints to support the World Space eco-feedback software prototype developed by Team Crystal in CS411W during the Spring 2023 semester at Old Dominion University.
 
## **Getting Started**

The World Space REST API is divided into four resource locations corresponding to key aspects of the prototype functionality:

### [*/grid*](https://github.com/Team-Crystal-ODU/world-space-api/wiki/Grid)
The /grid URI path is home to requests for regional electric generation data broken down by fuel type and grouped in hourly increments.

### [*/carbon*](https://github.com/Team-Crystal-ODU/world-space-api/wiki/Carbon)
The /carbon URI path provides summary and hourly calculations derived from wattage statistics and regional electricity fuel mix, including estimated carbon dioxide emissions attributable to computing time over the most recent five-day interval.

### [*/hardware*](https://github.com/Team-Crystal-ODU/world-space-api/wiki/Hardware)
The /hardware URI path provides an interface for collecting CPU and GPU wattage samples collected by the World Space prototype's local hardware monitoring daemon. Samples will be stored in a remote database, and hourly statistics will be calculated and updated continuously as new samples are banked.

### [*/game*](https://github.com/Team-Crystal-ODU/world-space-api/wiki/Game)
The /game URI path provides an interface for transmitting game state information needed to support the World Space prototype's interactive game world.
