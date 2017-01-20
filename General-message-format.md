All of the messages defined in the protobuf files are sub-types of a top level "Message".
[[images/Messages.png]]<br><br>
A typical interaction will go as follows: An active players client will send a "Request" to the host, and if successful the host will respond to the active player with an appropriate "Event", and also send the appropriate "Event" to all the other players.In the case of a successful build city interaction the BuildCity event sent to all players will be identical - It will include the location and colour of the built city.
[[images/interactions/BuildCity.png]]

In some situations the event message sent to the other players would differ from that sent to the active player. For instance upon a successful buy development card interaction the DevCardBoughtEvent sent to the active player would specify the actual development card received, but the DevCardBoughtEvent sent to the other players would not.
[[images/interactions/BuyDevelopmentCard.png]]

If for whatever reason the host decides to deny a request from a client it will respond with a FailureEvent only to the client. The host may include an error message string in the FailureEvent for debugging purposes eg. "Settlement denied, you do not have any settlement pieces remaining".
[[images/interactions/BuildSettlementFailed.png]]

The third type of message is an "Update". It remains to be seen to what extent updates will be incorporated into the inter-group protocol. I personally will be using many update messages for communication between my group's Javascript front-end and Java back-end, because in order to have a simple front-end and to keep most of the logic in the back-end I will be calculating the available actions, valid places to build roads etc. in my back-end and passing them to my front-end as update messages. I will stick to the inter-group agreed protobuf messages for communication with another group or an AI agent.
[[images/interactions/UpdateAvailableActions.png]]

The protobuf files I will use for front-end back-end communication *within* my teams implementation will *extend* the inter-group agreed protobuf messsages. It might be helpful to publish these extended protocol files for reference, making sure to clearly state that the extended form is for front-end back-end communication, and not for the inter-group messages. 
  