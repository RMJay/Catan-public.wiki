All of the messages defined in the protobuf files are sub-types of a top level "Message".
[[images/Messages.png]]
A typical interaction will go as follows: An active players client will send a "Request" to the host, and if successful the host will respond to the active player with an appropriate "Event", and also send the appropriate "Event" to all the other players.
[[images/interactions/BuildCity.png]]
