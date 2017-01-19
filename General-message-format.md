All of the messages defined in the protobuf files are sub-types of a top level "Message".
[[images/Messages.png]]<br><br>
A typical interaction will go as follows: An active players client will send a "Request" to the host, and if successful the host will respond to the active player with an appropriate "Event", and also send the appropriate "Event" to all the other players.In the case of a successful build city interaction the BuildCity event sent to all players will be identical. It will include the location and colour of the built city.
[[images/interactions/BuildCity.png]]

In some situations the event message sent to the other players would differ from that sent to the active player. For instance upon a successful buy development card interaction the DevCardBoughtEvent sent to the active player would specify the actual development card received, but the DevCardBoughtEvent sent to the other players would not.
[[images/interactions/BuyDevelopmentCard.png]]