### Attributes

```Java
	final int PORT = 3000;
	final String defaultHost = "localhost";
	private Socket socket;
	private String username;
	private PrintWriter out = null;
	private BufferedReader in = null;
	private BufferedReader stdIn = null;
```

### Constructor
```Java
	public Client(){
		username = null;
		try{
			//create socket
			socket = new Socket(defaultHost, PORT);
			//create writer
			out = new PrintWriter(socket.getOutputStream(), true);
			//create reader
			in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
			//read user input
			stdIn = new BufferedReader(new InputStreamReader(System.in));
			//messaging method
			communicate();
		}catch(Exception e){
			//todo handle exception
		}
	}
```



### Methods
<details>
<summary>setUsername</summary>

```Java
	public void setUsername(String _username){
		
		//check length
		if (_username.length() < 5 || _username.length() > 20){
			handleInvalidUsername(_username);
		}
		
		//special character check
		else if (validateUsername(_username)){
			username = _username;
		}
	}
```
</details>
This method takes one argument; a username. In the process, it checks the length of the username and if it contains any "illegal" characters.

<details>
<summary>handleInvalidUsername</summary>

```Java
	public void handleInvalidUsername(String _username){
		System.out.println(_username + " is not a valid username. Username must be between 5 and 20 characters.");
	}
```
</details>
This method takes one argument; a username. It handles the event that the username is outside the boundary length in setUsername().

<details>
<summary>boolean validateUsername</summary>

```Java
	public boolean validateUsername(String _username){
		//array of characters that are not allowed to be in username
		char specChar[] = {'!', '#', '%', '&', '/', '(', ')', '-', ' ', '^', '*', '.', ',', '@', '$', '{', '}', '[', ']'};
		//char userToChar[] = _username.toCharArray();
		
		//goes through the username and the special characters array, and checks for similarities
		for (int i = 0; i < _username.length(); i++){
			for (int j = 0; j < specChar.length; j++){
				if (_username.charAt(i) == specChar[j]){
					System.out.println("Username contains '" + specChar[j] + "' which is an illegal character.");
					return false;
				}
			}
		}	
		return true;
	}
```
</details>
This method takes one argument; a username. The method checks if the passed username contains any "illegal" characters, that potentially could cause problems cross-platform. If returns either a false or true value, given what conditions are met.

<details>
<summary>String getUsername()</summary>

```Java
	public String getUsername(){return username;}
```
</details>
This method returns the private username in a string.

<details>
<summary>communicate()</summary>

```Java
	public void communicate() throws IOException {
		readServer();
		String msg;
		boolean done = false;
		while(!done){
			msg = stdIn.readLine();
			if(msg.equals("/exit") || msg.equals("/close")){
				done = true;
			}
			out.println(msg);
			readServer();
		}
	}
```
</details>
WIP

<details>
<summary>readServer()</summary>

```Java
	public void readServer() throws IOException{
		String fromServer;
		fromServer = in.readLine();
		System.out.println("Server says: " + fromServer);
	}
```
</details>
WIP

<details>
<summary>tellServer()</summary>

```Java
	public void tellServer()throws IOException{
		String toServer = "Hello back";
		out.println(toServer);
		System.out.println("Sent: " + toServer);
	}
```
</details>
WIP