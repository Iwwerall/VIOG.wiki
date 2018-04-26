This guide is for a single masternode for Windows.

Basic requirements:

1000 VIOG. (Get It From Coinsmarkets, keep one thing in mind, there are 9 numbers on the coin markets)
Windows VPS (Zap hosting
So this is our process:

Download the Windows VIOG Portfolio.

https://github.com/Iwwerall/VIOG/releases/tag/v0.13.0.1

Open the tools and go to Debug Console, type "masternode genkey"

Save this masternode genkey in a text file anywhere.

In case you have encountered synchronization problems, access the Open Wallet configuration file.

Add these lines

masternode=1  
masternodeprivkey=TheKeyYouGotFrom MasternodeGenKey 
externalip=your.example.ip:9910 

addnode=80.211.132.158:9910
addnode=185.12.94.150:9910
addnode=107.178.104.111:9910
addnode=195.181.241.185:9910
addnode=23.95.60.236:9910
addnode=77.204.46.19:9910
addnode=193.178.228.89:9910
addnode=94.177.236.141:9910
addnode=212.237.50.13:9910
addnode=185.213.209.190:9910
addnode=37.235.133.59:9910
addnode=104.196.177.123
addnode=46.196.30.133:49226
addnode=23.95.216.157:9910
addnode=77.220.215.117:9910
addnode=220.230.113.79:9910
addnode=45.77.225.228:9910
addnode=108.61.190.151:9910
addnode=188.242.3.250:9910
addnode=193.178.228.89:9910
addnode=51.15.53.96:9910
addnode=195.181.241.185:9910 
addnode=80.211.132.158: 9910 
addnode=185.12.94.150: 9910 
addnode=107.178.104.111: 9910 
addnode=195.181.241.185: 9910 
addnode=23.95.60.236: 9910 
addnode=77.204.46.19: 9910 
addnode=193.178.228.89: 9910 
addnode=94.177.236.141: 9910 
addnode=212.237.50.13: 9910 
addnode=185.213.209.190: 9910 
addnode=37.235.133.59: 9910 
addnode=104.196.177.123 
addnode=46.196.30.133:49226 
addnode=23.95.216.157: 9910 
addnode=77.220.215.117: 9910 
addnode=220.230.113.79: 9910 
addnode=45.77.225.228: 9910 
addnode=108.61.190.151: 9910
addnode=188.242.3.250: 9910 
addnode=193.178.228.89: 9910 
addnode=51.15.53.96: 9910 
addnode=195.181.241.185: 9910

Once the portfolio is fully synchronized, send 1001 ViOG Coins your portfolio exchange once 1001 VIOG confirmation transaction go to the "debug console".

Next order type:

getaccountaddress 0

This will give you the payment address, send exactly 1000 VIOG to this address.

Once the transaction is confirmed, wait for 15 confirmations.

Restart your VIOG portfolio and access "Debug Console".

Type "masternode start."

You have successfully started yourasternode.




For your support if you decide to "Say thank you" my Viog address is : XiWc7dLHgYMEXL4VdeynqcJwvtU1Am75iV

