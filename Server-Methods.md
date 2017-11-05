
### Attributes

```Java  
private int port;
private ServerSocket serverSocket;
private LinkedList<ServerClient> listOfClients;
```

### Constructor


```Java
	Server(int _port) throws Exception {
		this.port = _port;
		listOfClients = new LinkedList<Client>();
		initialise();
	}
```
The constructor requires one parameter when called; a port.

### Methods

<details>
<summary>Main()</summary>

```Java
	public static void main(String[] args) {
		int port = 3000;
		
		try {
			
			Server server = new Server(port);
			server.run();
		
		} catch (Exception e) { System.out.println(e); }
	}
```
</details>
Main methods

<details>
<summary>Initialize()</summary>  

```Java  
	private void initialise() throws Exception {
		serverSocket = new ServerSocket(port);
		System.out.println("Server started on port " + port);
		//socket.close();
	}
```  
</details>  
This method initializes the server into a socket and a port, and prints out what port it has been set up on.



<details>
<summary>run()</summary>  

```Java  
	public void run() throws Exception {
		boolean shouldContinue = true;

		while(shouldContinue) {
			ServerClient newUser = new ServerClient(serverSocket.accept(), this);
			listOfClients.add(newUser);
			
			getUserList();

			Thread userThread = new Thread(newUser);
			userThread.start();
		}
		serverSocket.close();
	}
```  
</details>  
This method "runs" the server. It sets up a new instance of a client every time a new client connects, and runs it within a thread.


<details>
<summary>String getUserList()</summary>  

```Java  
	public String getUserList() {
		StringBuffer list = new StringBuffer();
		for(int i = 0; i < listOfClients.size(); i++) {
			System.out.println(i + " " + listOfClients.get(i).getUsername());
			list.append("["+i+"]" + ": " + listOfClients.get(i).getUsername()+",").append(" ");
		}
		return list.toString();
	}
```  
</details>  
This methods returns a String that contains a list of the users connected.

<details>
<summary>LinkedList getListOfClients()</summary>

```Java
	public LinkedList<ServerClient> getlistOfClients() {
		return listOfClients;
	}
```
</details>
This method takes the list of clients and turns it into a string and returns it so it can be used to select what user to chat with.

<details>
<summary>shutdown()</summary>

```Java  
	public void shutDown() {
		// shutdown
	}
```
</details>
This method shuts down the server.  

<details>
<summary>LinkedList getUsers()</summary)

```Java  
	public LinkedList<ServerClient> getUsers() {
		return listOfClients;
	}  
``` 
</details>  
This method returns the list of available clients in the lobby.
