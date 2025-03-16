Redwin Wiki Overview

Redwin PowerShell commands are encrypted and obfuscated to produce malware and make the hacker's job easier. This tool makes it difficult to detect malicious codes used in security tests. It hides the commands entered by users with XOR encryption, Base64 encoding and complex variable naming techniques. At the same time, obfuscation is done in order to bypass security software and test security.

PowerShell Payload & Socket Server

This code creates a server that offers a PowerShell payload list on a specific IP address and port. The server connects to the clients, receives incoming data and sends the PowerShell command given by the user to the client. It also prints the response from the connection to the screen.

Code Description:

socket: This module is used for communication between the client and the server.
pyload: This variable contains the list of PowerShell payload commands to be displayed on the server.
start_server(): The main function that starts the server.
server_socket.bind(): The server is started with the specified IP address and port.

server_socket.listen(5): The server starts accepting client connections.
The command received from the user is sent to the client with client_socket.sendall(command.encode()).

Payload Obfuscator with XOR Encryption and Base64 Encoding

This tool encrypts and obfuscates the PowerShell commands received from the user. The command is first hidden with XOR encryption, then encoded in Base64 format and variable names are randomly generated to provide obfuscation. As a result of this process, user commands are hidden in a way that they cannot be detected by malware.

Code Description:

random_var(): Generates random variable names. These names reduce the readability of PowerShell commands.

xor_encrypt(): Encrypts the given data with XOR encryption.

base64_encode(): Encodes the encrypted data in Base64 format.
split_string(): Provides Base64 encoded data in chunks.

generate_payload(): Obfuscates the user-supplied command with XOR encryption and Base64 encoding. Then, the hidden command is formatted by adding obfuscation to PowerShell.

Usage Instructions

PowerShell Payload & Socket Server

Step 1: When you open the tool to start the server, run the following command in place of winploit:

/connect

Step 2: The server will connect to the clients via the specified IP address and port. You can write the PowerShell commands you want to send to the client.

Notes: The server accepts every incoming connection and forwards the commands from the user to the client. This code is a structure used to transmit malicious payloads over the network. Therefore, it should be used with caution.

Payload Obfuscator with XOR Encryption and Base64 Encoding

Step 1: Start the feature by running the following command in the tool on the command line:

/bypass

Step 2: A prompt will appear on the screen to enter the PowerShell command. Type your command and press Enter.

Step 3: When the obfuscation process is complete, your PowerShell payload will be displayed on the screen in an encrypted and obfuscated form. You can use this encrypted command.

Features

PowerShell Payload List

On the server side, there are a number of pre-configured PowerShell payloads. These payloads can obtain network information, system information, capture Wi-Fi passwords, take screenshots, create reverse shells, and perform many other malicious operations. 2. XOR Encryption

The payload content is hidden with XOR encryption using a specific key. This makes it difficult to detect malware. 3. Base64 Encoding

Encrypted data is further hidden by encoding it in Base64 format. Base64 allows encrypted data to be converted into a readable format. 4. Obfuscation

Lolbin: You can get lolbins from the tool by typing /lolbin, it also tells you what purpose it is for, I was going to add more but I thought it would be confusing.

Avbypass: currently in demo but edr and amsi bypass added, you can look with /avbypass

Mlawares: You can see the usage of malwarwew types with /mlawares

/set (malware): with this, you can select your malware and the tool can write it to you

PowerShell commands are obfuscated with complex variable naming and code splitting operations, thus making it difficult for security software and manual audits to understand. User Feedback

This tool can be useful for penetration testing and security research, but should not be used for unethical purposes. You should always perform your security tests with permission and within legal limits.