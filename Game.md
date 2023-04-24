**Author:** Jeremiah Shelor

## **Overview**
Game state data to support the World Space prototype's gamification elements can be routed through the Game resource endpoint by appending `/game` to the host name. 

## **Supported Functions**
### GET */game*
Retrieve game state information currently stored on the remote server, including a breakdown of population and status of species currently active in the user's personalized ecosystem.

#### Parameters
`user`: The account name for the current user.

#### Responses
`200`: Response body containing JSON payload with game state information.

`400`: An error occurred, likely due to incorrect or unrecognized parameters.

#### Example Request
`/game?user=ecogamer`

#### Sample Response
![Screenshot from 2023-04-24 17-44-48](https://user-images.githubusercontent.com/25235320/234123469-a67a4c2a-fa57-4c38-8425-9ce116bb2ee3.png)

