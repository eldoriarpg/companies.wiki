# Company Management
## Founding a company

You can found a company with the `/company create <name>` command. After this you will have to pay a fee, which you need to confirm.

![image](https://user-images.githubusercontent.com/46890129/181905208-3bfa5903-940e-4f9c-b596-9c2bd5bc93bc.png)

Congratulation your company is founded!

## Inviting user

To invite a user, use the `/company invite <player>` command.

Once a player has been invited, the invitation needs to be confirmed within 1 minute by the invited player.

![image](https://user-images.githubusercontent.com/46890129/181905430-2f37b7df-6da7-4ee9-bfbf-9dd482446539.png)

## Managing your company
You can manage your company with the `/company` command. Everything you need is located there.

![image](https://user-images.githubusercontent.com/46890129/181905781-e395e8b4-629e-4c4e-b468-d8c4ef3cc576.png)

### Managing members
Click on the `[List]` button at members.

This will give you a list of all members of your company

![image](https://user-images.githubusercontent.com/46890129/181905941-74cfad86-d5be-46d1-900f-5ddb6b7cd9b6.png)

If you hover over the member, you will see their current online status and their permissions if they have some

![image](https://user-images.githubusercontent.com/46890129/181906069-db4cd1b8-e805-4f99-adcb-e0ee9ad9d134.png)

![image](https://user-images.githubusercontent.com/46890129/181906076-2ea81e54-0c6d-406e-be20-d483cd5d7b6f.png)

### Giving permissions
Click on the `[Permission]` button in your member list.

Clicking on a permission will disable or enable it.

![image](https://user-images.githubusercontent.com/46890129/181906120-68888242-5bda-4d24-b202-469215e61709.png)

### Managing Company Orders
Click on the `[List]` button next to orders.

This will show you a list of the currently active orders of your company.

#### Claiming a order
Once you claimed a order, only your company can deliver the goods for it.

To claim a order you need to find it. Open the order search by pressing on the `[Search]` button in your order list.

![image](https://user-images.githubusercontent.com/46890129/182018235-7f80daa9-4ac9-4e4d-878e-77323685a5fb.png)

You can change the values by clicking on the buttons. You can also change the ordering and sorting type of the results. Once you are done with configuring your search you can press on `[Search]` to see your results.

In our case we found one result for our search an a order of someone. You can hover over the order names to get some additional information. to claim it you need to click in the `[Info]` button.

![image](https://user-images.githubusercontent.com/46890129/182018377-fcd1cee9-3d94-4538-946a-a3470d16442e.png)

To claim it all you need is press on the `[Accept]` button. Once you pressed the button you have a configurable amount of time to deliver the goods. If you fail to deliver it the order will become unclaimed again and all already delivered items will be lost.

![image](https://user-images.githubusercontent.com/46890129/182018417-39f22e65-06a6-40fe-aee9-8c0b77bf5fca.png)

#### Deliver Goods for a order
Click on the `[Info]` button in your order list.

This will bring up a menu which allows you to deliver good by pressing on buttons with the amount you want to turn in. You can also see the remaining time here to deliver the goods.

![image](https://user-images.githubusercontent.com/46890129/182018571-5e274c19-d851-4b77-9142-d6b91451e01a.png)

Once all goods are delivered the order will be automatically complete and the goods will be delivered to the player which ordered the goods. All players which submitted goods will be payed equal to their contribution.

![image](https://user-images.githubusercontent.com/46890129/182018614-c7168cf1-9600-41f8-90b7-db9a3ae50a08.png)

# Order Management

## Creating a order
Open your order menu with the `/order` and press on the `[New Order]` button. Define a name for your order which will help you identify it in your order list. This name will be also visible to the companies, which will claim this order
![image](https://user-images.githubusercontent.com/46890129/182016305-ae01da08-9a51-4701-b853-abc94b1154c6.png)

This will bring up the order editor

![image](https://user-images.githubusercontent.com/46890129/182017622-a84a1fca-7e1a-4bc9-9029-6e10fd54709e.png)

Materials and price are configurable limits set by your server admin.
Currently you would be able to add up to 5 different materials with a total amount of 512 items.

Lets add a new item with a click on add

![image](https://user-images.githubusercontent.com/46890129/182017719-778ededa-1c3e-4514-85a4-a1917361db0d.png)

The last argument is the price. This will be the price of the amount of stones in our case. We will pay `1` to receive 64 stone. Additionally the plugin will show you the average, max and min price for 64 stone in the past and current orders to give you an understanding about the current price of this material.

Now we can at any point modify the amount and price of our entry. We can also remove it by using the buttons on our entry.

![image](https://user-images.githubusercontent.com/46890129/182018056-af280ad9-7b9e-425e-996d-3c18f4db7abc.png)

Once we are done with creating our order we will press on the `[Done]` button. Our order was created and is now ready to be claimed by a company.

## Receiving a order
Once your order got delivered you will receive a message. You can simply press on the button to receive your items.

![image](https://user-images.githubusercontent.com/46890129/182018762-5e85c692-5bee-4ca4-bba7-6dffe6e5898b.png)

If you didn't receive your items, for example because your inventory was full you can also get your goods via the `/order` menu, click on `[Info]` and on the `[Receive]` button.

![image](https://user-images.githubusercontent.com/46890129/182018954-4c35a97c-dfa1-47e9-b1fc-69fd3970371b.png)




