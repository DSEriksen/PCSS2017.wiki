The server runnable contains the following classes:  

**Server.class**  
This is the servers main class. It contains the methods for connecting and the setup of server-side connection.

**ServerClient.class**  
This is the servers serverside client object. The server creates a new object of this class for ever user that connects to the server. This class contains the methods for communication to the server with each connected (new instance of this class) client.