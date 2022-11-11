# SMB Port + Ports 445 and 139 Explained
* Server Message Block Protocol (SMB)- is a way for computers to talk to each other
  * a client-server communication protocol used for sharing access to files, printers, serial ports, and data on a network
  * carries transaction protocols for authenticated inter-process communication
* response-request protocol - a client makes specific requests and the server responds accordingly
* SMB uses port 445
* SMB has multiple dialects including, SAMBA, CIFS, TUXERA, etc…
* SMB is a network file sharing protocol that requires an open port on a computer or server to communicate with other systems. SMB ports are generally port numbers 139 and 445.
	* 139 - SMB dialects that communicate over NetBIOS
	* 445 - newer versions of SMB (after Windows 2000) on top of a TCP stack, allowing SMB to communicate over the Internet
* To check open ports- use netstat
