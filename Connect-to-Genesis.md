# Device Registration

## Step 1: Login to the Portal

You can login to Genesis at [vpn.jackgledhill.com](https://vpn.jackgledhill.com). You'll have been sent your username and password by Jack. 

Once in, you'll see a welcome page with a big black button that says "Open My Profile", press it. That'll take you to your list of peers - you can think of a peer as one device's VPN config. You'll need to create one for each device you wish to use Genesis on. 

![](https://github.com/Jack-Gledhill/genesis/blob/main/wiki/homepage.png?raw=true)
![](https://github.com/Jack-Gledhill/genesis/blob/main/wiki/peers_list.png?raw=true)

## Step 2: Create a Peer

You can create a peer by pressing the add symbol in the top right of the page. The button is next to a dropdown that should say "wg0". Leave it was "wg0", though it should be the only option available.

When you press the button, a form will pop up with a bunch of fields. The only one you need to worry about is the "Display Name", don't touch anything else. You should name it after something that helps you identify which device you're using this peer on - for example: desktop, laptop, phone, etc. Once you've added a decent name, scroll to the bottom and hit Save.

![](https://github.com/Jack-Gledhill/genesis/blob/main/wiki/peer_creation_name.png?raw=true)
![](https://github.com/Jack-Gledhill/genesis/blob/main/wiki/peer_creation_save.png?raw=true)

# Configure your Device

## Step 1: Download Wireguard

You'll need to install the appropriate client for your Operating System from [the Wireguard website](https://www.wireguard.com/install/). You'll likely be asked to give the app administrator permissions.

## Step 2: Download the peer

First, press the little eye icon on your new peer. This will open up an information modal. From there, you can either scan the QR code (mobile devices only) or download the file (desktops and laptops).

![](https://github.com/Jack-Gledhill/genesis/blob/main/wiki/peers_list_view.png?raw=true)

## Step 3: Add the configuration to the app

Exactly what you need to do will depend on your device/operating system.

### iOS / Android

This is pretty simple. Scan the QR code, give the peer a name (call it something like Genesis so you know which server it's for), then activate it.

![](https://github.com/Jack-Gledhill/genesis/blob/main/wiki/peer_qr_code.png?raw=true)
![](https://github.com/Jack-Gledhill/genesis/blob/main/wiki/app_create.png?raw=true)
![](https://github.com/Jack-Gledhill/genesis/blob/main/wiki/app_activate.png?raw=true)

### macOS / Linux / Windows

The screenshots here are of macOS but the process should be basically the same on Windows and Linux. First, download the peer file, then import it into the app and activate the VPN.

![](https://github.com/Jack-Gledhill/genesis/blob/main/wiki/peer_download.png?raw=true)
![](https://github.com/Jack-Gledhill/genesis/blob/main/wiki/wireguard_add.png?raw=true)
![](https://github.com/Jack-Gledhill/genesis/blob/main/wiki/wireguard_import.png?raw=true)
![](https://github.com/Jack-Gledhill/genesis/blob/main/wiki/wireguard_activate.png?raw=true)