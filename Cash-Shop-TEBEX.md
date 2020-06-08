YRPF provide a API for Tebex (https://www.tebex.io/)  
The API allow you to monetize your server with item packages.  
_(Only "item" is supported for now)_  
Demo: https://www.youtube.com/watch?v=WrFiwIkwGrA

## Create your Tebex Account
Go to https://server.tebex.io/register and create your account  
After that, create a webstore for Onset.  
![webstore](https://i.gyazo.com/fce60c94c23cbce39a07d17798e74bbf.png) 
After two screen click on this option for YRPF integration  
![inte](https://i.gyazo.com/35b47e45fcae15b42053f1b8e4043d65.png)  
Copy the **secret key** in yrpf/server_config in tebexSecretKey field
![sk](https://i.gyazo.com/5bead92155092921cd9b8b11dfc2214a.png)  
Launch your Onset Server, you will see in the upper right of the webpage that the server is connected with success.

## Add your first item in your shop
Tebex allow you to put item for sell on your webstore.  
For that create a **"package"** on Tebex.  
Select **"Game Package"**.  
Put a name, a image, a price and select the webstore for the package in "Servers".  
At the bottom of the page you need to create new event.  
Click on **"Add Event"** and put the following command into it :  
In the SelectBox select **"When a player purchase this package"** and **purchase_item 6 10**  
This command will add a item to the player when it will be connected so he will receive the **item id=6 (Bananas) x 10**.  
![item](https://i.gyazo.com/6004583316291270214da0c42403afd8.png)