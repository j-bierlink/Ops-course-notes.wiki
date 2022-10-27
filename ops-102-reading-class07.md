These articles give background, protocols and directions for using Remote Desktop Protocol. 
# SHH Protocol – Secure Remote Login and File Transfer
SSH – Secure Shell – method of remote login from one computer to another. Uses include: providing secure access for users and automated processes, interact and automated file transfers, issuing remote commands, and managing network infrastructure and other mission critical components. Works in the client-server model – client drives connection, uses a public key to verify identity of server. Uses symmetric encryption and hashing algorithms to ensure privacy and integrity of data. 

Authentication – most common options are passwords and public key authentication. Keys are used for automation and sometimes by administrators for single sign-ons (also known as smartcards – CAC and PIV) Need strong policies for production and termination. 

Encryption and Integrity protection – once connected, transmitted data is encrypted, traffic between communicating parties is protected with industry standard encryption algorithms (AES- advanced Encryption Standard and SHA-2-standard hash algorithms)
# RDP and How to Use It – Windows only protocol
Windows Remote Desktop Connection allows users to connect to a remote Windows PC or server via internet or local network. This is through the Remote Desktop Protocol (RDP). Must need 2 components: and RDP server and an RDP client (client must have client app installed). 
To enable RDP, under settings icon press System>Remote Desktop and toggle “enable remote desktop” to on. 
Tips: 
1.	Don’t allow open RDP connections over internet
2.	Enable Network Level Authentication (NLA)
3.	Restrict RDP connections to non-administrators.
4.	Limit password attempts
5.	Use complex, secure passwords
6.	Set RDP for maximum encryption
