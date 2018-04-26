Linux Masternode Guide

BEFORE YOU BEGIN, YOU WILL NEED:


-	1,000 VIOG

-	a running Linux Machine ( preferably Ubuntu 16.10 x64)

-	Putty ( can be downloaded in www.putty.org , Take the version putty.exe (the SSH and Telnet client itself)

-	The commands will be highlighted in yellow

IMPORTANT NOTICE: Linux is case sensitive


Updating server, adding needed repository and installing the prerequisites:


Login to your Linux VPS with Putty as shown in the picture:



[url=http://zupimages.net/viewer.php?id=18/17/9onp.jpg][img]https://zupimages.net/up/18/17/9onp.jpg[/img][/url]
https://zupimages.net/up/18/17/9onp.jpg
http://zupimages.net/viewer.php?id=18/17/9onp.jpg
<a href="http://zupimages.net/viewer.php?id=18/17/9onp.jpg"><img src="https://zupimages.net/up/18/17/9onp.jpg" alt="" /></a>





Put in the credentials that you used to create your machine:




http://zupimages.net/viewer.php?id=18/17/m1yg.jpg
https://zupimages.net/up/18/17/m1yg.jpg
[url=http://zupimages.net/viewer.php?id=18/17/m1yg.jpg][img]https://zupimages.net/up/18/17/m1yg.jpg[/img][/url]
<a href="http://zupimages.net/viewer.php?id=18/17/m1yg.jpg"><img src="https://zupimages.net/up/18/17/m1yg.jpg" alt="" /></a>




After you logged in we need to update the server with the latest updates: Put in the commands in order, if it asks for confirmation just enter Yes or press enter.

1)	sudo apt-get update

2)	sudo apt-get upgrade

3)	sudo apt-get dist-upgrade

After the updates are done we are going to install the basics with the libraries for the linux wallet. The hardening/security of the linux(ufw package) will be explained in a different guide.

sudo apt-get install software-properties-common nano libboost-all-dev libzmq3-dev libminiupnpc-dev libssl-dev libevent-dev unzip vim htop ufw

We need to add a extra repository to install the last libraries:

sudo add-apt-repository ppa:bitcoin/bitcoin

Press Enter to Confirm
 
Again we update the repository by typing:

sudo apt-get update

Now we are ready to install the last libraries:

sudo apt-get install libdb4.8-dev libdb4.8++-dev



Downloading and starting the linux wallet

First we create a folder you can choose a name for this, for the ease of use I will name it viog:

mkdir viog

After that we browse to that folder:

cd viog

You should see a screen as shown below:




http://zupimages.net/viewer.php?id=18/17/yegy.jpg
https://zupimages.net/up/18/17/yegy.jpg
[url=http://zupimages.net/viewer.php?id=18/17/yegy.jpg][img]https://zupimages.net/up/18/17/yegy.jpg[/img][/url]
<a href="http://zupimages.net/viewer.php?id=18/17/yegy.jpg"><img src="https://zupimages.net/up/18/17/yegy.jpg" alt="" /></a>





Now you are ready to download the linux wallet:

wget https://github.com/Iwwerall/VIOG/releases/tag/v0.13.0.1

remember we installed some prerequisites, if they are done correctly the next command wil work without error:

unzip viog-linux-0_12_1_1.zip

the output should be something like the screenshot below:



http://zupimages.net/viewer.php?id=18/17/ji6j.jpg
https://zupimages.net/up/18/17/ji6j.jpg
[url=http://zupimages.net/viewer.php?id=18/17/ji6j.jpg][img]https://zupimages.net/up/18/17/ji6j.jpg[/img][/url]
<a href="http://zupimages.net/viewer.php?id=18/17/ji6j.jpg"><img src="https://zupimages.net/up/18/17/ji6j.jpg" alt="" /></a>





We can delete the zip file by typing the command:

rm -rf viog-linux-0_13_1_1.zip
 
Please enter the commands below as shown. I`ll explain the function of the commands as we proceed.

This command is used to start the wallet, you won`t see any info except that the server started. We will use a different command to provide queries and get responses.

sudo ./viog–daemon

The output should be like the screenshot below:



http://zupimages.net/viewer.php?id=18/17/3kh2.jpg
https://zupimages.net/up/18/17/3kh2.jpg
[url=http://zupimages.net/viewer.php?id=18/17/3kh2.jpg][img]https://zupimages.net/up/18/17/3kh2.jpg[/img][/url]
<a href="http://zupimages.net/viewer.php?id=18/17/3kh2.jpg"><img src="https://zupimages.net/up/18/17/3kh2.jpg" alt="" /></a>



Enter the next command:

This command is to see if the wallet is initialized,

sudo ./vioge-cli getinfo

If it is ready the output should be as shown in the screenshot below:

 
http://zupimages.net/viewer.php?id=18/17/qw5x.jpg
https://zupimages.net/up/18/17/qw5x.jpg
[url=http://zupimages.net/viewer.php?id=18/17/qw5x.jpg][img]https://zupimages.net/up/18/17/qw5x.jpg[/img][/url]
<a href="http://zupimages.net/viewer.php?id=18/17/qw5x.jpg"><img src="https://zupimages.net/up/18/17/qw5x.jpg" alt="" /></a>


Enter the following command:

sudo ./viog-cli getaccountaddress 0

This command is used to see your wallet adres. Please note the output in a notepad file as it is needed afterwards. You can select in the screen and it wil automaticly copy the text, you just need to paste this in the notepad file.

The output should be something like the screen below:


http://zupimages.net/viewer.php?id=18/17/hnvb.jpg
https://zupimages.net/up/18/17/hnvb.jpg
[url=http://zupimages.net/viewer.php?id=18/17/hnvb.jpg][img]https://zupimages.net/up/18/17/hnvb.jpg[/img][/url]
<a href="http://zupimages.net/viewer.php?id=18/17/hnvb.jpg"><img src="https://zupimages.net/up/18/17/hnvb.jpg" alt="" /></a>




Enter the next command:

sudo ./viog-cli masternode genkey

This command is used to generate the private masternode key, please copy the output in the notepad file you created a moment ago. This one is also needed afterwards.


The output should be about the same as the screenshot below:


http://zupimages.net/viewer.php?id=18/17/lslk.jpg
https://zupimages.net/up/18/17/lslk.jpg
[url=http://zupimages.net/viewer.php?id=18/17/lslk.jpg][img]https://zupimages.net/up/18/17/lslk.jpg[/img][/url]
<a href="http://zupimages.net/viewer.php?id=18/17/lslk.jpg"><img src="https://zupimages.net/up/18/17/lslk.jpg" alt="" /></a>




To edit the config file we need to stop the wallet. Please enter the command below to stop the wallet:

sudo./viog-cli stop

The output should be the same as shown in the screenshot:



http://zupimages.net/viewer.php?id=18/17/rr2k.jpg
https://zupimages.net/up/18/17/rr2k.jpg
[url=http://zupimages.net/viewer.php?id=18/17/rr2k.jpg][img]https://zupimages.net/up/18/17/rr2k.jpg[/img][/url]
<a href="http://zupimages.net/viewer.php?id=18/17/rr2k.jpg"><img src="https://zupimages.net/up/18/17/rr2k.jpg" alt="" /></a>

 
Now we can edit the masternode file you can do this by entering the next command:

sudo nano ../.viog/viog.conf

This wil open a text editor that is empty at this moment

Please copy the text below but change the highlighted text, the masternodeprivkey is the one you have generated and stored in your notepad file, the external ip obviously the public ip of your vps:

listen=1

server=1

daemon=1

setgenerate=true

externalip=123.23.14.1:9910

rpcallowip=127.0.0.1

rpcthreads=40

rpcuser=mydesireduser

rpcpassword=mydesiredpassword

maxconnections=24

masternode=1

masternodeprivkey=7rNJN9A2KJGxxxxxxxxxxxxxpByHxxxxxxxxxxxxxxxx x

addnode=95.170.176.157:9910

addnode=195.24.73.164:9910

addnode=193.211.139.26:9910

To paste this the text you just need to right click in on the screen.

Push on your keyboard the buttons control/ctrl in combination with the X key. Nano will ask you now if you want to save your config. Confirm with the Y key. Press afterwards enter to confirm the file name.

You will get back to the shell screen as shown below in the screenshot:



http://zupimages.net/viewer.php?id=18/17/l9s1.jpg
https://zupimages.net/up/18/17/l9s1.jpg
[url=http://zupimages.net/viewer.php?id=18/17/l9s1.jpg][img]https://zupimages.net/up/18/17/l9s1.jpg[/img][/url]
<a href="http://zupimages.net/viewer.php?id=18/17/l9s1.jpg"><img src="https://zupimages.net/up/18/17/l9s1.jpg" alt="" /></a>




Now we can start the wallet again by using the following command:

sudo ./viog–daemon

It takes some time until the wallet has initialized and it starts seeding blocks, you can check if it is by typing the following command:

sudo ./viog-cli getinfo

The output should be the about the same as the screenshot below:
 

http://zupimages.net/viewer.php?id=18/17/7txc.jpg
https://zupimages.net/up/18/17/7txc.jpg
[url=http://zupimages.net/viewer.php?id=18/17/7txc.jpg][img]https://zupimages.net/up/18/17/7txc.jpg[/img][/url]
<a href="http://zupimages.net/viewer.php?id=18/17/7txc.jpg"><img src="https://zupimages.net/up/18/17/7txc.jpg" alt="" /></a>



Notice the line „blocks“: 256, this is the seeding of the block height. This will be the same as the one you see on http://blockexplorer.viog.org:3001/

At the moment of writing it is: 81360

Leave the wallet updating this until it is in sync with the block explorer. Depending on the internet speed of the vps it wil take a couple of minutes.

You can always chech with the getinfo command to see which height the server got.



Provide the collateral and starting the masternode

As stated in the beginning of the guide you should have 1000 VIOG ready in your windows wallet or any other VIOG wallet you use. This is a collateral of 1000 VIOG that is being locked in your masternode.

Send your exactly 1000 VIOG, not less or more, also untick „Substract transaction fee from amount“to the wallet you noted in a notepad file, the one used in this example is: XfwJ2tnguxxxxxxxxxxxxxxxxxxctHH
 
Now we wait about 30-60minutes until the network has 15 confirmations. You can always check this in your windows wallet as shown below in the screenshot:



http://zupimages.net/viewer.php?id=18/17/58fs.jpg
https://zupimages.net/up/18/17/58fs.jpg
[url=http://zupimages.net/viewer.php?id=18/17/58fs.jpg][img]https://zupimages.net/up/18/17/58fs.jpg[/img][/url]
<a href="http://zupimages.net/viewer.php?id=18/17/58fs.jpg"><img src="https://zupimages.net/up/18/17/58fs.jpg" alt="" /></a>



If you run the commands that follow, it will just give you an error that there are no 15 network confirmations. It won’t do anything wrong, so don’t worry.

The command to start the masternode is:

sudo ./viog-cli masternode start

It should give as output: Masternode succesfully started

The command to check the masternode status is:

sudo ./viog-cli masternode status

The output should be similar to:


http://zupimages.net/viewer.php?id=18/17/kzry.jpg
https://zupimages.net/up/18/17/kzry.jpg
[url=http://zupimages.net/viewer.php?id=18/17/kzry.jpg][img]https://zupimages.net/up/18/17/kzry.jpg[/img][/url]
<a href="http://zupimages.net/viewer.php?id=18/17/kzry.jpg"><img src="https://zupimages.net/up/18/17/kzry.jpg" alt="" /></a>


Now we wait about 7 hours and you will get everytime 2.5 VIOG.

The command to check your wallet amount:

sudo ./viog-cli getwalletinfo

Thank you for following this guide, if you wish to support us please donate some VIOG to: XiWc7dLHgYMEXL4VdeynqcJwvtU1Am75iV
