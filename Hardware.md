**Author:** Jeremiah Shelor

## **Overview**
Local GPU and CPU wattage samples can be sent to the World Space API `/hardware/` endpoint for storage and aggregation. Samples will be used to calculate carbon dioxide emissions estimates based on real-time regional electric grid conditions.

## **Supported Functions**
### POST */hardware*
Submit a sample of GPU and CPU wattage for remote storage.

#### Parameters
`user`: The username of the account with which to associate the sample.

#### Schema
`timestamp`: The time the sample was taken, as a string in ISO format (`YYYY-MM-DDTHH:MM:SS`).

`watts`: A set of two (`string`: `float`) key-value pairs, `gpu_watts` and `cpu_watts`.

#### Responses
`200`: Sample collected successfully.

`400`: An error occurred, likely due to data being submitted in a format the application is not expecting.

#### Example Query String:
`/hardware?user=ecogamer`

#### Example Request Body:
![Screenshot from 2023-04-24 17-29-12](https://user-images.githubusercontent.com/25235320/234121004-9e801cbb-26dc-4c5a-b742-a0eea6c4214b.png)

#### Example Response:
![Screenshot from 2023-04-24 17-29-46](https://user-images.githubusercontent.com/25235320/234121090-1020aef2-d600-4144-a45f-7a030efbd1e2.png)


