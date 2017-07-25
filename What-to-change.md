# TCP
TCP connections are not secure, just RAW TCP packets are sent!  
We plan to use an `SSL certificate` to encrypt the sent packets, and another one to decrypt the received.  
But using static `SSL certificate` could lead to decryption by those scums who call themselves **Reverse Engineers**, and then they just keep nagging about how bad **hackers** are! So simply f*** those scums.  
Back on the track, to make the decryption **IMPOSSIBLE**, we are going to implement a method to send the first packet encrypted with a Public Key containing a `PASSWORD`.  
That PASSWORD is used by both, the *SERVER* and the *BOT* until disconnection.  
While connected, all sent and received packets are encrypted with a Public Key and that PASSWORD which is generated *randomly*.  
The both sides, server and bot, have 2 certificates, a Private one and a Public one.  
The Public one is used to encrypt the packets that will be sent to the other side that has the Private one, so it decrypts them with the Key and the PASSWORD.  
Both sides have a Private version of the other side's Public one and a Public version of the other side's Private one.  
This way, decryption is **IMPOSSIBLE** (until proven wrong).  
# Tor Files
No changes to come yet.