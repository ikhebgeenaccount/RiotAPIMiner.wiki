# Sequencer
[Current source version]()  
[Experimental source version](https://github.com/ikhebgeenaccount/RiotAPIMiner/blob/dev/src/com/ihga/api/Sequencer.java)
***

A Sequencer can be used to repeatedly request the same thing from a Requester, but every next request the arguments get incremented. This is particularly useful if you want to obtain a lot of something: matches have matchIds, which are sequential. This means that if you have a matchId from some point in time, you can obtain every other match after that by incrementing that matchId every time you request a match.

## Constructing
_Constructor_  
`Sequencer(Requester requester, String endpoint, HashMap<String, Object> startArgs)`  
_Arguments_  
`requester` - The Requester that the Sequencer uses to send requests to the Riot API  
`endpoint` - An [endpoint identifier]()  
`startArgs` - A `HashMap` containing the arguments from which the Sequencer starts  

_Constructor_  
`Sequencer(Requester requester, String endpoint)`  
_Arguments_  
`requester` - The Requester that the Sequencer uses to send requests to the Riot API  
`endpoint` - An [endpoint identifier]()  

## Sequencing requests
After you have created a Sequencer, calling `next()` returns a `JSONObject` with the response from the Riot API requested with the starting arguments, and increments those arguments. Calling `next()` again, returns the response from the Riot API requested with the incremented arguments, and so on.

## Misc
* You can also set a maximum amount of requests a `Sequencer` can send, through `setRequestCap(int cap)`. Setting the cap to 0 means that it is uncapped.  
* Decrementing arguments can be done by calling `decrementArguments()`.