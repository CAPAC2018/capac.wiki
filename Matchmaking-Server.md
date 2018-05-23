## This is the server application that will be responsible for all the matchmaking processes and database management.

* For the matchmaking process we will receive data (requests) from the clients (mobile apps) and put them in a queue. When the queue gets updated the server will send the new updated list to all its clients updating their list of events, matchmakes and lobbies. [**Levi** - I would propose to not send the events to client, rather the client should load the events when he needs it from the server]
* During these updates, the server will also send notifications to the mobile apps, notifying the users about various changes (completed matchmake, lobby updates etc.).
* The activities list will also be received by the mobile application from this server, thus ensuring easy and fast updates to the list, without having to release app updates.
* The server will have 2 types of queues: a queue for parties(3+ users) and a queue for matchmakes(2 users).
* The matchmaking will be based on various factors, for example, time, location, gender, age.
* The matchamking will be made when a certain percentage (to be decided) of this factors is met.
* The server will also function as a database, storing all the user data from the mobile app.