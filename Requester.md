# Requester
[Current source version]()  
[Experimental source version](https://github.com/ikhebgeenaccount/RiotAPIMiner/blob/dev/src/com/ihga/api/Requester.java)
***

A Requester sends requests to a Riot API endpoint and returns a JSONObject with the response.

## Constructing
_Constructor_    
`Requester(RiotAPI api)`  
_Arguments_  
`api` - The RiotAPI to send the requests through

## Sending requests
A request can be send by calling `request(String endpoint, HashMap<String, Object> arguments)`, where `endpoint` is an [endpoint identifier]() and `arguments` a `HashMap` containing the arguments for the endpoint.
