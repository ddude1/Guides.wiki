This guide will show you how to setup a cold node. This means the masternode itself doesn't hold any coins, they are all in your local wallet.

##Things you might need to follow this guide.

##Local Stuff:

 - Putty: http://www.putty.org/
 - Putty Gen: See link above
     Part of the Putty installer, allows you to create key files to switch from password based auth to key based auth. 

      **Recommended!**

***

## ServerStuff:

- Linux VPS. I recommend vultr 1GB VS for 5$ a month. [Vultr](https://www.vultr.com/?ref=7225181 )
-  Firewall setup and fail2ban setup. For security.
- In case you need help setting up VPS, see this guide. Linux Setup Quick Guide

***

## Steps for VPS.  **Single MN.**
- Login to VPS 
- Install dependencies using the following command

`	sudo apt-get -y update && sudo apt-get -y install build-essential libssl-dev libdb++-dev libboost-all-dev libcrypto++-dev libqrencode-dev libminiupnpc-dev libgmp-dev libgmp3-dev autoconf autogen automake libtool git`

`sudo apt-get install libdb5.3++`

`sudo add-apt-repository ppa:bitcoin/bitcoin`

`sudo apt-get update`

`sudo apt-get install libdb4.8-dev libdb4.8++-dev -y`



### STEP 1 : Prepairing masternodes

    1 - Choose the place where you will hold you masternodes dirs (you need 1,5Gb free space for every masternode)
    2 - Create folder "CheeseMN1" there
    3 - Copy file "Cheese-qt.exe" in folder "CheeseMN1"
    4 - Create in folder "CheeseMN1" new folder "data"
    5 - Copy file "blk0001.dat" and folder "txleveldb" in created folder "data" from the existing %appdata% folder for Cheese
    6 - Rename "Cheese.exe" to the "Cheese-mn1.exe" 
    7 - Press Win+R and type "cmd" and press Enter
    8 - Now type there:

> echo start Cheese-mn1.exe -datadir=./data > %homepath%/Desktop/startmn1.cmd
    
    9 - Move file "startmn1.cmd" from Desktop to the "CheeseMN1" folder
    10 - Repeat the process from step 2 for each masternode you want to created, with changing mn1 to mn2, mn3
    11 - Run startmn1.cmd, startmn2.cmd and startmn3.cmd, wait for complete loading wallets and complete syncing with blockchain
    12 - Now you can exit from each running masternode wallets

### STEP 2 : Prepairing controller wallet

    1 - Open your main wallet where you have your coins
    2 - Go to Recieve tab
    3 - Press button "New address" and enter "MN1" in Label (do not check "Stealth address")  
    4 - Send to this address exactly 250000 Cheese
    5 - Wait for 1 confirmation of transaction and go to the Debug console
    6 - Run command "masternode genkey" and write down generated key (this is your masternode private key)
    7 - Run command "masternode outputs" and write down hexnumbers (this is your masternode tx) and digit after ":" (this is tx index)
    8 - Go to Masternodes tab and switch to the "My Masternodes"
    9 - Press button "Create"
    10 - Enter "Alias" - "MN1" (do not use spaces and special charatcers)
    11 - Enter "Address" - "YOUREXTERNALIP:PORT" (your external white ip and port for masternode)
    12 - Enter "Privkey" - masternode private key you generated with "masternode genkey"
    13 - Enter "TxHash" - masternode tx from "masternode outputs" command
    14 - Enter "Output Index" - tx index from "masternode outputs" command
    15 - Now you can press "Ok"
    16 - Repeat process from step 2 for MN2 and MN3. With renaming MN1 to MN2 and MN3 and changing port

***

*When you get to step 7 "masternode outputs" in second time you will see 2 lines with txhash and index. You must choose the new line with txhash.
When you get to step 7 "masternode outputs" in third time you will see 3 lines with txhash and index. You must choose the new line with txhash.*

***

    17 - Press "Update" and you will see all three masternodes in list with status "Not in the masternode list."
   
***

### STEP 3 : Configuring masternodes

    1 - Go to "CheeseMN1/data" folder
    2 - Open "Cheese.conf" in Notepad
    3 - Type there:

> port=PORT
> masternode=1
> masternodeaddr=IP:PORT
> masternodeprivkey=PRIVKEY
        
    4 - Replace PORT with port for your Masternode 1, IP:PORT with your external white ip and the same port for you Masternode 1
    5 - Replace PRIVKEY with masternode private key you generated with "masternode genkey" in controller wallet for Masternode 1
    6 - Save it and repeat process for Masternode 2 and Masternode 3 using a different value for the port.

### STEP 4 : Starting masternodes

    1 - Now you can start all your masternodes with "startmn1.cmd", "startmn2.cmd" and "startmn3.cmd"
    2 - Go to controller wallet, check that your coins in Masternode 1, 2 and 3 addresses have at least 15 confirmations.
    3 - Go to Masternodes tab and switch to the "My Masternodes"
    4 - Press "Start All"

Thats all folks. You have created 3 working masternodes.

> _**If this guide helped you, please feel free to throw some cheese at me : CXRav19t6ZcdgUgKJ5FqG3Gp4hpmMV6u7c**_
