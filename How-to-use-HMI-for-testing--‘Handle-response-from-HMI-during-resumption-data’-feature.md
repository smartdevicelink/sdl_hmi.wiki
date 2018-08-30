1.   Start HMI and SDL 
2.   Checkout to settings screen, press Settings button
You will see disabled RPC Control button until an app is registered

![](https://github.com/smartdevicelink/sdl_hmi/blob/c6728d37e542a854aab5ffa237d4f9e05ca51d9a/images/additional_images/first_screen.png)

3.    Register any app for enabling RPC Control button
4.    See the screen with the list of registered apps

![](https://github.com/smartdevicelink/sdl_hmi/blob/c6728d37e542a854aab5ffa237d4f9e05ca51d9a/images/additional_images/second_screen.png)

5.    Choose any app. Then you will see the next screen with RPC properties.

![](https://github.com/smartdevicelink/sdl_hmi/blob/c6728d37e542a854aab5ffa237d4f9e05ca51d9a/images/additional_images/third_screen.png)
choose any result code for presented RPCs.

### Also, you can see the buttons Back, Save and Reset to default.

**Back button** - If you press this button, chosen result codes will not be saved, and it will return to apps list screen.

**Save button** - Saves all changes and returns to apps list screen.

**Reset to default** - Resets all changes to default value which is “SUCCESS”. But doesn’t save it. You should to press Save button for save after reset. If press “back button” after reset it will nothing to save.

As example we chose “REJECTED” result code for “AddSubmenu” request.

We can see on the screen that HMI received “AddSubmenu” request, 
and in response HMI sends error code which is “4” = “REJECTED”.
![](https://github.com/smartdevicelink/sdl_hmi/blob/c6728d37e542a854aab5ffa237d4f9e05ca51d9a/images/additional_images/four_screen.png)
 