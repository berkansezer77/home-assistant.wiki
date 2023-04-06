![1](https://user-images.githubusercontent.com/84282504/230358938-8df68e07-82b5-44e5-ba7b-ec7b8bd4e9d1.gif)

Part 1 is the topbar section. This where the person and the light cards exist. 

Person cards design belongs to Rhysb from the community. I just tweaked it a bit. Rhysb has many designs and codes based on css on the mushroom page at the community. 

You can check his work at:

https://community.home-assistant.io/t/mushroom-cards-build-a-beautiful-dashboard-easily/388590/6334

Okay lets start with the code. 

Topbar has two main screens. First visible one is where the chips exist. The second part is the light control page. You can swipe from right to left navigate between pages. 

Line 7 is the part where two pages are clarified with swiper card code. Line 19 is where the first visible part starts. Line 1850 is the part where the second page(Light control page) starts. 

![image](https://user-images.githubusercontent.com/84282504/230360879-6bd1949e-3eae-4136-9962-3315dc8025e1.png)

Line 23 is where the menu chip exist. This chip activates the kiosk mode with a single tap feature. Kiosk mode simply disables the sidebar and topbar of home assistant to give the user a complete full page experience. When you tap menu icon page displays as full screen. To exist just double tap the menu icon. 

![image](https://user-images.githubusercontent.com/84282504/230361341-db8475fc-2c03-4a28-b7bd-2c9afaa9bcfd.png)

To activate the kiosk mode certain code should be written into the configuration raw. To do that 

![image](https://user-images.githubusercontent.com/84282504/230361620-f1b5fd08-0276-492c-a7b2-b851b075cdf2.png)


CLick on the three dots and choose Raw Configuration Editor. 

Your configuration sample should be like for Kiosk mode to function properly. 

![image](https://user-images.githubusercontent.com/84282504/230361805-2d5ca6bc-9f1d-4320-9042-69d159002892.png)

Line 38 is the place where person card starts. First card is for myself. I used browser mode to display this card. When you click the person chip a browser mode popup appear and person card will be inside of that popup. 

![image](https://user-images.githubusercontent.com/84282504/230362338-49617c39-87f4-4c79-aabf-28beaf5bc957.png)

Pop up cards are inserted into tap action. You can also change this with double_tap_action or hold_action as well. So our person card starts at line 42. 

```ruby
                    tap_action:
                      action: fire-dom-event
                      browser_mod:
                        service: browser_mod.popup
                        data:
                          title: Berkan
                          content:
```
This code has to be well placed in order for popup to run properly. The content of the card starts at line 49 under "content" section. 

![image](https://user-images.githubusercontent.com/84282504/230363515-44d4caaa-2007-45a6-a7d5-b63a15c4375c.png)

This is my person card. Starting at line 49. 

You can change person.berkan_sezer fields to your name. If you are using home assistant companion app and get the location details there won't be a problem.

There are a few things you should be careful at this person cards. I have added "Places" integration into the card so that I can see the open address of the person. You can download "Places" integration from Hacs. After you download it restart your home assistant. When everything is up go to integrations page and search for "Places". Now you have to setup places information for the people you want to display. My configuration is down below. 

![image](https://user-images.githubusercontent.com/84282504/230365076-786c5fe6-0aa0-43df-b3c0-25ee28b434f4.png)

After submitting you should now have a new sensor named "sensor.berkan_konum". Now go to the developer tools and look for the attributes of this card. 

![image](https://user-images.githubusercontent.com/84282504/230365559-301bf369-ca46-45c4-9552-3d1b45a98095.png)

After selecting it attributes should appear. 

![image](https://user-images.githubusercontent.com/84282504/230365682-52a46ee6-f2e4-4c1a-9663-c3982bde896f.png)

What I need from those attributes is "Formatted Address". That is what I used in my design.

The places part at the persons card starts at line 207. At line 210 I Used formatted address from the "Places" integration. 

Line 245 is where I took work and home distance data from Google Maps integration. I am not going to go deeply on this but I can say alternatively you can use wize integration here as well. There are many youtube vıdeos on waze and google maps installations to Home Assistant. 

Line 486 is where I sent my mobile phone(iOS) a emergency sms to make sound on phone and locate it. For this message I use notify service of Home Assistant. 

```ruby
                                    tap_action:
                                      action: call-service
                                      service: notify.mobile_app_berkan
                                      data:
                                        message: I'im here you idiot
                                        data:
                                          push:
                                            sound:
                                              name: default
                                              critical: 1
                                              volume: 1
```

With the above code starting at line 489 I can use this service to notify my companion app at my phone. Rhysb also added some little information to the css code explaining what the line is for. 

![image](https://user-images.githubusercontent.com/84282504/230478247-50732e9a-cb02-4333-a873-e0deb70bea7b.png)

