Welcome to the chat-server wiki!

**Dependency**: -Rabbit MQ Server running on the same server
**Stack**: - Java,Spring Boot,Websockets

**Websocket EndPoint** :- "/input"
**Websocket Destination Prefix** :- "/app"

**NOTE :-** client will subscribe to "/topic/<clientId>"

**Controller Mapping** :- "/message"

**# Information Flow**

1.Message pass to the server via WebSocket to a common point.
2.It Will be passed to RabbitMQ Producer, where it will be filtered out if it is duplicate.
3.It will pushed to a Rabbit MQ queue.
4.Lister is there on this queue, which we get the data and broadcast to particular client Websocket
.

To Scale It Up:-
Apply the Load Balancer on the front.
Run Multiple server of this application.
_NOTE :- If this application need to be run on multiple server we have to implement the Hazel cast and rabbit mq server ip need to be taken from etc host file_



**# To Test It At Current Point**

1.Start the Rabbit Server on the machine.
2.Run this Spring boot Application
3.Navigate to _http://localhost:8080/_
4.Add unique id on right most input box and click on start server.
5.Add some other id on DestinationId Input Box .4
6.Add you Message and click on send.


To Simulate the chat, run this URL on 5 multiple tabs, and start server with ids [1,2,3,4,5]
Now send Message to any of these Ids, or send a message to yourself.


As we are using messaging queue , it will not cause a bottleneck, when ever the load increase we can increase he application server which will in increase the producer and cosumer of queue by itself.
Only thing which is not implemented to run it on multiple server is Hazel Cast.
Comment Note is Added in the code where HazelCast is Needed.




