In order to host games yourself instead of utilizing an autohost, it is necessary that your hosting port be forwarded on your router.

When you click on `Host Battle`

![image](https://user-images.githubusercontent.com/369586/155867567-109d1bcf-b443-454a-a261-f28d6669bd3c.png)

You will be prompted for some information.

![image](https://user-images.githubusercontent.com/369586/155867585-6d0e2219-f7d9-4ffb-bec5-dc666c6d40af.png)

In this instance, you will need to specify the port that SkyLobby will use to host the battle. The default port is `8452`, however, you may use any port that you wish.

For `Nat Type`, set it to `0: none`

Players will be able to join your battle regardless of whether you properly set up the port forwarding or not, so having people in your battle lobby is not an indicator of whather you set it up properly. Future versions of SkyLobby may have functionality to check and make sure that the port is accessible from the outside world, but as of right now, that functionality does not exist.

# Getting IP Addresses

In order to forward a port, you will need two things. The IP of your router, and the local IP. In windows, click on start and type in `cmd`. The first result should be `Command Prompt`:

![image](https://user-images.githubusercontent.com/369586/155867603-f0935c3a-daec-45d0-92df-b32f83bdc0b6.png)


Press enter and a command prompt window will appear. In the command prompt window, type `ipconfig` and press enter.

![image](https://user-images.githubusercontent.com/369586/155867643-a7d3c6f7-fc8e-4423-b60c-27a108811507.png)

Several Adapters may be listed. If your computer is connected via an ethernet cable, then the adapter name you need will probably be named `Ethernet adapter Ethernet <number>:`. If you are on wifi (you should not be trying to self host via wifi), it will likely have `wifi` in the name.

The IP addresses you need are `IPv4` and `Default Gateway`. The IPv4 address corresponds to your own computer. That is your computer's address on your local area network. The Gateway address corresponds to your router's address.

# Forwarding the port

Open up a web browser, and type in the Gateway address and press enter

![image](https://user-images.githubusercontent.com/369586/155867666-07abf2f0-b222-4c39-8dd5-5425cabdf7d8.png)

Here is where things start to diverge a little bit, as not everyone has the same router model and brand. Luckily, portforward.com has lists of router models and specific instructions for each one. You can find instructions for your specific router here [Portforward.com Router List]([Open Port](https://portforward.com/router.htm)).

# Windows Firewall

After you have forwarded the port on your router, you must still open ports in windows. This is pretty simple, but it is a step that is often forgotten by would-be self-hosters.

## Windows Firewall with Advanced Security

Click Start and type in `Windows Firewall`. Select `Windows Firewall with Advanced Security`

![image](https://user-images.githubusercontent.com/369586/155867680-b22db521-5121-4306-85d4-8cc3759b144b.png)

Once the window has opened, highlight `inbound Rules`, and click `New Rule` in the top right:
![image](https://user-images.githubusercontent.com/369586/155867689-4fa17048-5654-49d0-b5dc-34854ab27a9f.png)

In the New Rule Dialog, put the radio button in `Port`

![image](https://user-images.githubusercontent.com/369586/155867697-fdfdcf16-b29c-4e2a-a225-fca1f4044aec.png)

Put the radio button in `UDP`. Put the Second radio button in `Specific Local Ports`, and type in the port number that you forwarded on your router, and click next

![image](https://user-images.githubusercontent.com/369586/155867702-8dac79c9-0ec9-4065-8e58-869814abf557.png)

Put the radio button into `Allow the Connection`, and click next

![image](https://user-images.githubusercontent.com/369586/155867705-053321f9-565a-456b-afc9-731aed8b313e.png)

Put check marks in the `Domain`, `Private`, and `Public` boxes, and click next

![image](https://user-images.githubusercontent.com/369586/155867715-1f00b65a-5ff3-492c-b5b5-3e0fb7f38ed4.png)

Give your Rule a Name. It doesn't matter what the name is, but you should name it something that describes what it is for, such as `Skylobby Hosting Port` or something similar, and Click Finish

![image](https://user-images.githubusercontent.com/369586/155867730-a1a14ead-d7a5-4904-99d7-5caadf707627.png)

**REPEAT THIS PROCEDURE FOR ANOTHER NEW RULE BUT SELECT TCP THIS TIME!**

**CREATE THE EXACT SAME RULES IN OUTBOUND RULES MAKING SURE THAT THEY ARE SET TO `ALLOW CONNECTION`**

