This is the server application that will be responsible with the matchmaking process

* For the matchamking process we will recieve data (requests) from the clients (mobile apps) and put them in a queue. When the queue gets update the server will send the new updated list to all it's clients updating their list of events, matchmakes and lobys.
* The server will have 2 types of queues: a queue for parties(3+ users) and a queue for matchmakes(2 users).
* The matchmaking will be based on various factors, for example: time, location, gender, age.
* The matchamking will be made when a certain percentage (to be decided) of this factors is met.
* The server will also function as a database, storing all the user data from the mobile app.