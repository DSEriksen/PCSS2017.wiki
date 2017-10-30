### Attributes

```Java
	private Socket connection = null;
	private Server server;
	private String name = "David Sebastian, Architect of Destruction"; //placeholder name
```

### Constructor
```Java
	Client(Socket _connection, Server _server) {
		this.connection = _connection;
		this.server = _server;
	}
```  
The constructor requires two parameters when called; a socket and a server instance.


### Methods

<details>
<summary>String getName()</summary>
```Java
	public String getName() {
		return name;
	}
```
</details>
This method returns a private String (username) when called.

<details>
<summary>run()</summary>

```Java
public void run(){
		try {
			PrintWriter outputServer = new PrintWriter(connection.getOutputStream(), true);
			BufferedReader inputServer = new BufferedReader(new InputStreamReader(connection.getInputStream()));

			//input = name; 
			//name = inputServer.readLine();
			outputServer.println("Hello, love");

			while (true) {
				String fromClient = inputServer.readLine();
				System.out.println("Client sent: " + fromClient);
				String msg = fromClient == null || fromClient.equals("") ? "null" : fromClient;
				outputServer.println(msg);
				
				if (fromClient.equals("/exit")) {
					break;
				}
				if (fromClient.equals("/list")){
					outputServer.println(server.getUserList());
					
				}
			}
		} catch (Exception e) { System.out.println(e);}
		
	}
```
</details>
This methods runs the process setting up the client connection. It monitors and controls the input from the client, and responds accordingly.
