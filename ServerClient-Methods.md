### Attributes

```Java
        private Socket connection = null;
	private Server server;
	private PrintWriter outputServer;
	private BufferedReader inputServer;
	private String username = "";
	private int sUser;
	private ServerClient cUser = null;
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
<summary>run()</summary>

```Java
public void run(){
		try {
			outputServer = new PrintWriter(connection.getOutputStream(), true);
			inputServer = new BufferedReader(new InputStreamReader(connection.getInputStream()));
			
			sendMsg("Enter username");
			username = recieveMsg();
			
			// handle invalid username here
			while(!checkUsername(username)) {
				outputServer.println("Please enter a different name: ");
				username =  recieveMsg();
			}
			
			sendMsg("would you like to join the lobby or select a user to chat with? (w/c)");
			String choice = recieveMsg();
			
			if(choice.equals("w")) {
				sendMsg("Waiting for a chat partner");
				recieveMsg();
				
			} else if(choice.equals("c")) {
				outputServer.println( server.getUserList() + " please select a user to chat with");
				sUser = Integer.parseInt(recieveMsg());
				
				selectUser(sUser);
				
			} else {
				sendMsg("Go fuck yourself");
			}
			// at this point username is ok
			//outputServer.println("Welcome " + username);

			
			outputServer.println("Now chatting");
			while (true) {
				String message = recieveMsg();
				sendMsgChat(message);
			}
		} catch (Exception e) { System.out.println(e);}
	}

```
</details>
This methods runs the process setting up the client connection. It monitors and controls the input from the client, and responds accordingly.

<details>
<summary>sendMsg()</summary>

```Java
	public void sendMsg (String msg) {
		outputServer.println(msg);
	}
```
</details>
This method is responsible for sending messages to clients from the server.

<details>
<summary>sendMsgChat</summary>

```Java
public void sendMsgChat()(String msg) {
		cUser.outputServer.println(msg);
		
	}
```
</details>
this method is responsible for sending messages from one client to another.

<details>
<summary>String recieveMsg()</summary>

```java
public String recieveMsg() throws Exception{
		String fromClient = inputServer.readLine();
		System.out.println("Client sent: " + fromClient);
		String msg = fromClient == null || fromClient.equals("") ? "null" : fromClient;
		
		if (fromClient.equals("/exit")) {
			return "exiting...";
		}
		if (fromClient.equals("/list")){
			outputServer.println(server.getUserList());
		}
		
		return msg;
	}
```

</details>
This method is responsible for recieveing messages from the clients to the server.

<details>
<summary>goToLobby()</summary>

```Java
	public void goToLobby()throws Exception{
		outputServer.println("Would you like to join the lobby or select a user to chat with? (join/select)");
		boolean choiceMade = false;
		
		// var for storing input
		String choice;
		
		while(!choiceMade && !request){
			choice = recieveMsg();
			
			if(choice.equals("select")) {
				outputServer.println(server.getUserList() + " please select a user to chat with");
				sUser = Integer.parseInt(recieveMsg());
				selectUser(sUser);
				choiceMade = true;
			} else {
				outputServer.println(server.getUserList() + " please select a user to chat with. ENTER to refresh or 'select' to pick someone");
			}
		}
	}
```
</details>
This method puts the client into the lobby and awaits input.

<details>
<summary>selectUser()</summary>

```java
public void selectUser(int sUser) throws Exception{
		ServerClient cUser = new ServerClient(connection, server);
		cUser.username = server.getlistOfClients().get(sUser).getUsername();
		cUser.cUser = this;
		System.out.println("the result was: " + sUser);
		
		System.out.println(cUser.username);
	}

```
</details>
This method lets a client choose which user they want to chat with from a client list

<details>

<summary>String getUsername()</summary>

```java
public String getUsername() {
		return username;
	}

```

</details>
This method returns the username.

<details>
<summary>setUsername()</summary>

```java
	public void setUsername(String _username) {
		username = _username;
	}
```

</details>
This method sets the username so that it can be used.

<details>
<summary>boolean checkUsername()</summary>

```java
public boolean checkUsername(String _username){

		boolean validUser = true;
		//method for handling an invalid username. Can contain more actions if neccesary.
		//check length
		if (_username.length() < 5 || _username.length() > 20){
			System.out.println(_username + " is not a valid username. Username must be between 5 and 20 characters.");
			validUser = false;
		}

		//special character check
		//array of characters that are not allowed to be in username
		char specChar[] = {'?','!', '#', '%', '&', '/', '(', ')', '-', ' ', '^', '*', '.', ',', '@', '$', '{', '}', '[', ']', 'æ', 'ø', 'å'};
		//char userToChar[] = _username.toCharArray();

		//goes through the username and the special characters array, and checks for similarities
		for (int i = 0; i < _username.length(); i++){
			for (int j = 0; j < specChar.length; j++){
				if (_username.charAt(i) == specChar[j]){
					System.out.println("Username contains '" + specChar[j] + "' which is an illegal character.");
					validUser = false;
				}
			}
		}
		return validUser;
	}
}
```

</details>
This method is responsible for making sure that the username is okay but checking which characters are in teh username and either accepting it or denying it.

<details>
<summary>sendRequest()</summary>

```Java
	public void sendRequest(ServerClient sender) {
		request = true;
		this.cUser = sender;
	}
```
</details>

<details>
<summary>String getUsername()</summary>

```Java
	public String getUsername() {
		return username;
	}
```
</details>
This method returns a private String (username) when called.