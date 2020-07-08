Awesome! It took some tinkering but everything is working great now!

Thanks for posting the screenshots and details in this thread...[@stoehrmark's post from Jan. 2019 ](https://community.home-assistant.io/t/hayward-aqualogic-prologic-automation/52340/21?u=raerae1616) really helped!

I haven’t found any clear/consolidated instructions on proper setup of the USR-TCP232-304, but the critical details are all there between the HomeAssistnat thread above, the device manual, and in the notes from [@swilson in github here...](https://github.com/swilson/aqualogic/wiki/RS%E2%80%90485-Notes)

The [manual for the USR-TCP232-304 is located here...](https://www.usriot.com/download/M0/USR-TCP232-304-User-Manual_V1.0.3.01.pdf)

The screenshot finally helped me understand that there is a **TCP Server** working mode that I had not fully gleaned from the online manual, and that then related fields for *TCP Client* get disabled while another critical field get enabled...

It needs to be set to **TCP Server** mode so that clients like HomeAssistant can connect to it using TCP; which the manual documents as the robust/reliable method of maintaining a connection with minimal risk of data packet loss (vs UDP).

After selecting the server mode then the **Local Port Number** field is visible and enabled but defaulted to 0 (zero)!

The manual states that a port Value of **0 (zero)** means that it will use a random port number, so we need to set a specific port value here where I used 4328 (the reversed characters of 8324; the default port for *TCP Client* Mode):

![TCP Server Configuration](images/TCP Server Configuration - 2020-07-05 23_34_07-USR-TCP232-304.png)
[[images/TCP Server Configuration - 2020-07-05 23_34_07-USR-TCP232-304.png]]

So after assigning a specific port number in the *Local Port Number* with *TCP Server* working mode and then using the **USR-TCP-Test** software I was able to finally connect successfully, and validate the data streaming from the Hayward Pool Controller using my Windows PC as a *TCP Client* to test. The software runs on windows and allows testing of connectivity to help isolate any issues with either the device configuration or with with HomeAssistant configuration.

![USR-TCP232-Test|690x458](images/2020-07-05 23_28_26-USR-TCP232-Test  RS232 to Ethernet Convert tester.png) 

And of course then the [HomeAssistant AquaLogic integration instructions](https://www.home-assistant.io/integrations/aqualogic/) made more sense as to what port it needed configured in the configuration.yaml so that HA can successfully connect as a client:
![Hass Configuration Yaml - 2020-07-05 23_46_56-Configurator - Home Assistant|487x87](upload://q7rT8g4o7rTuFXNfIg2r7ducgMS.png) 

Once HomeAssistant is configured and running -- no errors in logs, etc. You can validate that a client has connected in the Web UI of the USR-TCP232-304 (see highlighted IP of connected client and data being transmitted):
![Connected Client Verification|593x500](images/ConnectedClient - 2020-07-05 23_33_28-USR-TCP232-304.png) 

**And Voila! My HA entities appeared and were finally reporting data.  The sensors and switches both immediately started working for me...**
![Lovelace UI Example|571x500](images/Lovelace UI - AFF7E8C5-BAAE-47C9-A11C-C6DB0A7CF7F1.png) 

Thanks for the excellent work [@swilson](https://github.com/swilson), I def. owe you a beer / coffee for going the extra mile and adapting the shared knowledge of the Hayward protocols into a HomeAssistant integration!

And I hope these additional details will help the next person :slight_smile: