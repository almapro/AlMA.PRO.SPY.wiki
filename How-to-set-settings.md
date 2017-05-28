There are many settings to set, depending on your server and IRC.  
# Common Settings
The following settings need changing, wither or not you're using **TOR**:  
1. password: This is a **MD5** version of the `password` variable in `connect.php` file.  
2. botname: This is useful if hacking with different purposes. This will be the name of each bot connects to you.  
3. logfile: Replace the part where it says `AlMA.PRO.SPY.log` with anything or leave as it is.  
4. keysfile: Replace the part where it says `AlMA.PRO.SPY.keys` with anything or leave as it is. In case you're using a different `KeyLogger`, leave it as it is.  
5. configfile: Replace the part where it says `AlMA.PRO.SPY.dat` with anything or leave as it is.  
6. imapserver: The IMAP server which the bot should look for the settings in case the `C&C server` is down.  
7. imapport: The IMAP service port (143 or 993). In case you're using none of the default ports, please **DO NOT** use `SSL`.  
8. imapuser: IMAP username to login with.  
9. imappass: IMAP password.  
10. imapmaster: An Email to search for and fetch settings of mails received (last mail only).  
11. apsshuser: A username to use when authorizing an APSSH connection.  
12. apsshpass: A password to use when authorizing an APSSH connection.  
13. usbspread: Wither or not to spread on USB devices.  
14. IRCS: An IRC server for the bots to connect to and receive live commands from there. [Check IRC Commands wiki](https://github.com/almapro/AlMA.PRO.SPY/wiki/IRC-Commands)  
15. IRCP: IRC service port.  
16. IRCSSL: Wither or not the IRC is SSL (port can't tell).  
17. IRCM: A nickname the has control over bots, plus special commands. [Check IRC MasterNick Commands](https://github.com/almapro/AlMA.PRO.SPY/wiki/IRCC-ommands#masternickcommands)  
18. IRCB: A nickname for the IRC bot that'll receive report tag and respond to them. [Check IRC bot](https://github.com/almapro/AlMA.PRO.SPY/wiki/IRC-Bot)  
19. IRCCH: IRC channel.
20. IRCOnTor: Wither or not IRC is on **TOR**. (NOT RECOMMENDED TO BE TRUE! [Check TOR problems](https://github.com/almapro/AlMA.PRO.SPY/wiki/TOR-Connection#problems))  
21. Light: Wither or not the bot should be a light version. [Check Bot's versions](https://github.com/almaproAlMA.PRO.SPY/wiki/botsversions)  
22. KeyLogDef: Wither or not `KeyLogger` will start with the bot's startup. (Keep it False/0 for now! [Check this :(](https://github.com/almapro/AlMA.PRO.SPY/wiki/Current-Problems#extras) )  
# Tor Settings
If your server is on **TOR**, you should only change the following:  
1. Find and replace any `http://SITE` with your `http(s)://host.onion` server.  
2. Set `onTor` to True/1.  
3. Set `TorProxies` to a text file (with any extension) containing `TOR proxies` that can reach your server on **TOR** (not yet used). [Check TOR connection problems](https://github.com/almapro/AlMA.PRO.SPY/wiki/TOR-Connection#problems)  
4. Set `TorFiles` to the directory containing `TOR-part-*.rar` files (directory listing is not needed). DO NOT USE A **TOR** HOST FOR THOSE. [Check CPanel setup](https://github.com/almapro/AlMA.PRO.SPY/wiki/CPanel-Setup#torfiles)  
5. Set `Unrar` to a URL from where to get the `Unrar` executable. DO NOT USE A **TOR** HOST FOR THOSE.
6. Set `Unrar3dll` to a URL from where to get the `Unrar3dll` dll.   DO NOT USE A **TOR** HOST FOR THOSE.
# Non-Tor Settings
1. Find and replace any `http://SITE` with your `http(s)://host` server.  
2. Set `onTor` to False/0.  
3. No more, enjoy.
