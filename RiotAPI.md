# RiotAPI
[Current source version]()  
[Experimental source version](https://github.com/ikhebgeenaccount/RiotAPIMiner/blob/dev/src/api/RiotAPI.java)
***

RiotAPI builds the URLs that are used to request data from the Riot API.

## Constructing RiotAPI
_Constructor_  
`RiotAPI(String key, String region)`  
_Arguments_  
`key` - The API key  
`region` - The region (EUW, NA, etc)

## Creating URLs
A URL can be build through two ways:  
1. You can call `getEndpointUrl(String endpoint, HashMap arguments)` with an endpoint identifier (see [Supported endpoints](https://github.com/ikhebgeenaccount/RiotAPIMiner/wiki/Supported-endpoints) for a list of endpoint identifiers) and a `HashMap<String, Object>` containing the arguments that you want to pass to the endpoint.  
2. You can request a specific endpoint's URL, passing a `HashMap` to the method directly. See [Supported endpoints](https://github.com/ikhebgeenaccount/RiotAPIMiner/wiki/Supported-endpoints) for the corresponding method for each endpoint.