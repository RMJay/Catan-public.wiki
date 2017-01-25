At the most basic level, for the purposes of our protocol we have the following architecture.     
[[images/ArchitectureBasic.png]]
One group runs a game server and four agents connect to play a game of Catan. These agents may be be from any group, including from the group running the game server.
     
    

When you come to implement your Catan agent you will discover that the situation is a little more complicated. In practise when you implement your agent with a user interface your agent itself will be split into two parts - the Agent Server and the UI, and there will need to be communication between your Agent Server and your UI. Your Agent Server only ever has to serve your own groups UI (or other modules, as you see fit). It is not a requirement that another groups UI or AI needs to work with your Agent Server. The communication between your UI and your Agent Server is entirely at your discretion - you may or may not choose to use protobuf messages.  
[[images/ArchitectureExpanded.png]]
You may wonder if you can just directly use the intergroup protobuf messages to communicate between your UI and Agent server... and while it is possible, you will run into issues when you try to implement this.