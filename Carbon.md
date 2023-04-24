**Author:** Jeremiah Shelor

## **Overview**
A carbon dioxide emissions summary can be retrieved by querying the World Space API Carbon resource, reachable by appending`/carbon` to the host name. 
## **Supported Functions**
### GET */carbon*
Returns a five-day summary of estimated carbon dioxide emissions based on a user's CPU and GPU wattage samples.
#### Parameters
`user`: Specifies the username of the account for retrieving associated wattage samples.
#### Responses
`200`: Response body containing JSON of summary emissions information and source data for a chart visualization of hourly wattage and regional electric energy mix.

`400`: An error occurred, possibly due to missing or malformed parameters.
#### Example Query String:
`/carbon?user=ecogamer`
#### Sample Response (Truncated):
![Screenshot from 2023-04-24 17-16-29](https://user-images.githubusercontent.com/25235320/234118756-0427ca40-2f6a-4937-b48e-1670fd8f2ba2.png)

