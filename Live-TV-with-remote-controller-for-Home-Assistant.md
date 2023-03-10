_**If you like you can support my work.**_

<a href="https://www.buymeacoffee.com/berkansezer" target="_blank"><img src="https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png" alt="Buy Me A Coffee" style="height: 41px !important;width: 174px !important;box-shadow: 0px 3px 2px 0px rgba(190, 190, 190, 0.5) !important;-webkit-box-shadow: 0px 3px 2px 0px rgba(190, 190, 190, 0.5) !important;" ></a> 

***
# # Live TV with remote controller for Home Assistant

<img src="https://user-images.githubusercontent.com/84282504/224300442-dbf770ea-8f72-466d-b318-ca9d4f4ab96d.png" width="450">

# Installation
**How do I install this theme?**

This not a python or anything else coded software but just a code. 

**This is hard because I don't have any code knowledge.**

Don't worry. I have a manual for setup. Everything is explained there and it is super easy to install. 

**Where are the codes ? **

Everything you need is in this wiki page. 🎉

**I don't have the multimedia files you used. ? **

Well they are included as well. Just check below. 🎉

## Page Properties:

- LiveTV. See what is on your AndroidTV screen. (Streaming services like Netflix don't allow to passthrough images due to copyrights)
- Works with any Android TV and Fire TV. 
- Customizable buttons. Use your own created scripts with the remote controller.
- Fully control your AndroidTV from your remote. 
- Send text to Android TV. 
- Launch apps or movies from outside your home. 
- You can even assign buttons for other devices to your remote. For example you can turn your air conditioner on and off from the remote through using scripts.  
- Posters with a click to start the show or movie. 

Note: The view on your TV are still images not continuous video stream and there is a 3s delay. Netflix doesn't allow you to see any view when activated even when you are on the menu screen. So I used a blank netflix image. Prime video and Disney Plus lets you to see the menu and start a show but again due to copyright issues playing content images are still not being streamed. 

## Screenshots: 

<img src="https://user-images.githubusercontent.com/84282504/224309384-1ace6ae1-afd4-47a7-aaa2-da36f2303036.png" width="250">
<img src="https://user-images.githubusercontent.com/84282504/224308853-395383c0-a86a-47d4-8a5c-eb75448e43fe.png" width="250">
<img src="https://user-images.githubusercontent.com/84282504/224309199-7ac03fb9-4f2b-4acd-9089-2a376ab8a874.png" width="250">

## What we need ?:

- Vertical Stack in Card: [Vertical Stack in Card](https://github.com/ofekashery/vertical-stack-in-card)
- Fireremote Card : [FireRemote Card](https://github.com/PRProd/HA-Firemote/)
- Generic Camera : [Generic Camera](https://www.home-assistant.io/integrations/generic/)
- Android TV integration : [Android TV](https://www.home-assistant.io/integrations/androidtv/)
- Card Mod: [Card-Mode](https://github.com/thomasloven/lovelace-card-mod)

## Download Multimedia files:

- Files are located at: [Multimedia files](https://github.com/berkansezer77/home-assistant/blob/main/pages/livetv-with-remote-controller/remote-card.zip)

Page Code: 

- To install the page you need this code: [Page Code](https://github.com/berkansezer77/home-assistant/blob/main/pages/livetv-with-remote-controller/pagecode)

## Manual:

To get live images from your Android TV first the Android Tv integration has to be installed. Then we need to install Generic camera to get live images from the tv. You can find the links above in the what we need section.

My Generic Camera configuration: 

<img src="https://user-images.githubusercontent.com/84282504/224317357-7bdda2e4-1084-4948-b499-3a6090bf715c.png" width="250">

Note: On the top of the page at the still image section enter this : 

http://192.168.1.68:8123{{ states.media_player.fire_tv_192_168_1_86.attributes.entity_picture }} 

192.168.1.68:8123 is my home assistant adress. Change it with yours. And also my firetv entity is "media_player.fire_tv_192_168_1_86" change it with yours too. 

When done click submit. Now you should see the image from your android TV. 

## Firemote installation:  

This is an easy one. Install it from Hacs. When finished the firemote card should appear on your card section. 

<img src="https://user-images.githubusercontent.com/84282504/224318829-48e9a082-3a96-4c6e-a7cc-3b8ea4282cf2.png" width="250">

When you select it a first screen comes like this : 

<img src="https://user-images.githubusercontent.com/84282504/224319021-44103371-f443-4283-84f0-cee0bbdebbdd.png" width="250">

Okay now from entity at the top choose your android TV. 

![image](https://user-images.githubusercontent.com/84282504/224319595-00e5cd49-ffd1-453f-8414-d7e212e21840.png)

After you selected your instance the remote should come at the right. Not it is time to test the buttons. If a button does not respond on your Android TV you should try other methods in "Compatibility Mode" section.

![image](https://user-images.githubusercontent.com/84282504/224320416-e94917b4-0e74-4983-b609-951b835d0a4f.png)

Try all of those events. One will suit you. Don't forget to test multiple buttons to see if all of them are full working. 

Now in the app launch button choose your Android TV apps you would like to see on the remote. These apps should start on your Android TV when you pressed them. They are also highlited when they are activated.

![image](https://user-images.githubusercontent.com/84282504/224322310-079f6bed-408f-481b-96a4-fae7892d172f.png)
 
Scale part is the place where you choose how big your remote picture should appear on your screen. 

## _Button Overrides_

Okay this where fun begins. You can customise any buttons on the remote with your own scripts. If none of the methods on the "Compatibility Mode" suited your needs you can then try button overrides. 

The buttons that can be overwritten has been described at the bottom of this page. 

https://github.com/PRProd/HA-Firemote/

Available key commands for Android TV Adb commands are:

POWER
SLEEP
HOME
UP
DOWN
LEFT
RIGHT
CENTER
BACK
MENU

So suppose we want to use those available commands in a script. Let's create one for "UP" arrow and place it in the remote. Go to the script section of your Home Assistant instance. Then create new. 

Your script should be like this:

```ruby
alias: Test Up Arrow
sequence:
  - service: androidtv.adb_command
    data:
      command: UP
    target:
      entity_id: media_player.fire_tv_192_168_1_86
mode: single
icon: mdi:arrow-up
```

Run the script if it is succesful then you can now place it into your remote. 

Placing is very easy. Your new script entity name is: 

"script.test_up_arrow"

So we skip the "script." part and take the name "test_up_arrow" and place it into our firemote code. To do that press code editor athe cards page 

![image](https://user-images.githubusercontent.com/84282504/224325869-f5e3ac48-47e6-49c2-9c31-ea13e32a8253.png)

Your before code should be like this : 

![image](https://user-images.githubusercontent.com/84282504/224325979-fea805bb-e401-408c-8f52-43177d295629.png)

Now we should override the "up-button". To do that just place this code like that : 

```ruby
button_overrides:
  up-button:
    script: test_up_arrow"
```

Now the up button on the remote is placed with our script. With this method you can even power on your air conditioner from the remote. Just create a script for turning it on and off and override the button you like on the remote. 

Overrideable buttons on the firemote card: 

<img src="https://user-images.githubusercontent.com/84282504/224326688-5d930998-33a2-4a2c-b07f-a25e84aaacee.png" width="250">

So your final code should be like : 

```ruby
type: custom:firemote-card
entity: media_player.fire_tv_192_168_1_86
device_type: fire_tv_cube_third_gen
compatibility_mode: default
app_launch_1: prime-video
app_launch_2: netflix
app_launch_3: disney-plus
app_launch_4: hulu
button_overrides:
  up-button:
    script: test_up_arrow  
```

## Code explanation: 

Code is very simple. Just 146 lines. 

I used 3 conditional cards here for the tv display.

1) Line 5: İt displays everything when Android Tv is on and Netflix off. 
2) Line 40: Netflix doesn't allow you to display anything when activated due to copyrights. So in order to have blank screen I decided to display a Netflix logo when it is on. 

Question ? How does Home Assistant understand that Netflix is on ? 

I used a template switch. 

```ruby
  - platform: template
    switches:
      netflix_on_menu:
        value_template: "{{ is_state_attr('media_player.fire_tv_192_168_1_86', 'app_id', 'com.netflix.ninja') }}"
        turn_on:
          service: switch.turn_on
          target:
            entity_id: switch.target
        turn_off:
          service: switch.turn_off
          target:
            entity_id: switch.target
```

Enter this code to your configuration.yaml. Save it and on developers tool main page click "Template Entities". Your new switch should appear after that. With this switch whenever Netflix is started the switch should turn on and when it is closed the switch will also be closed. 

3) Line 73: Now we have the last conditional chip for displaying our Android TV when it is off. As you see box shadow is not placed in card mode starting from line 94. This shadow box gives ambilight kind of an effect to the tv display. But when the tv is off the ambilight should be off too.
4) Line 107: This is where we place our firemote card. We have created one before. You can also create your own instance and place it here starting from line 111. 

One last update: 

In my instance everything on the firemote remote worked well with: 

```ruby
compatibility_mode: strong
``` 

But one thing went wrong. When I power up my Fire TV it worked succesfully. But when I tried to put it into sleep it didn't work. So I used an input boolean to override Firemote "power-button". The boolean I created is named "input_boolean.remote_power". I want that boolean to power off and on my firetv so I created an automation for that. 

```ruby
alias: Remote - Power
description: ""
trigger:
  - platform: state
    entity_id:
      - input_boolean.remote_power
    to: "on"
    id: firetv-on
  - platform: state
    entity_id:
      - input_boolean.remote_power
    to: "off"
    id: firetv-off
  - platform: template
    value_template: >-
      {{ is_state('media_player.fire_tv_192_168_1_86', 'idle') or
      is_state('media_player.fire_tv_192_168_1_86', 'paused')  or
      is_state('media_player.fire_tv_192_168_1_86', 'standby') }}
    id: Firetv-status-On
  - platform: template
    value_template: >-
      {{ is_state('media_player.fire_tv_192_168_1_86', 'off') or
      is_state('media_player.fire_tv_192_168_1_86', 'unavailable') }}
    id: firetv-status-off
condition: []
action:
  - choose:
      - conditions:
          - condition: trigger
            id: firetv-on
        sequence:
          - service: androidtv.adb_command
            data:
              command: POWER
            target:
              entity_id: media_player.fire_tv_192_168_1_86
      - conditions:
          - condition: trigger
            id: firetv-off
        sequence:
          - service: androidtv.adb_command
            data:
              command: SLEEP
            target:
              entity_id: media_player.fire_tv_192_168_1_86
      - conditions:
          - condition: trigger
            id: Firetv-status-On
        sequence:
          - service: input_boolean.turn_on
            data: {}
            target:
              entity_id: input_boolean.remote_power
      - conditions:
          - condition: trigger
            id: firetv-status-off
        sequence:
          - service: input_boolean.turn_off
            data: {}
            target:
              entity_id: input_boolean.remote_power
mode: single


``` 

As you can see this boolean, when turned on, powers the firetv and when turned off it puts firetv to sleep. But my Firetv can also go to sleep after a certain period. In that case the boolean will also stay turned on although the firetv is off. This will cause an unresponsive touch when I click the power button on the remote. I have to press again. So in order to prevent that I also used template conditions for my boolean. When the firetv is on "Standby", "İdle" or in "Pause" mode the bollean should turn on. When in "off" and "unavaliable" the boolean should turn off. 

So final step I created a script with that boolean.

```ruby
alias: Remote - Power
sequence:
  - service: input_boolean.toggle
    data: {}
    target:
      entity_id: input_boolean.remote_power
mode: single

```  

Now my remote responds to my power actions very smoothly. 

![image](https://user-images.githubusercontent.com/84282504/224337674-0fb007d5-9ceb-471c-beb4-1482e94671bb.png)

## Use the card with Browser Mode : 

You might want to use this remote card with browser modes pop up card. You can find a sample configuration in below page. 

https://github.com/berkansezer77/home-assistant/blob/main/pages/livetv-with-remote-controller/browser-mode-popup

Browser Mode is very easy. Just install it from Hacs and register your device. 

![image](https://user-images.githubusercontent.com/84282504/224341302-f3c53325-1681-4397-9e1e-1753a79f67e0.png)


You have to register for every other device individually. 

## Use it with Netflix Movie Posters. (Works onlu on Netflix)

You can have Movie Posters in the page. 

<img src="https://user-images.githubusercontent.com/84282504/224343576-13274741-695d-41c0-be00-4c2977fa5795.png" width="250">

This is very easy too. All you need is a script containing the id of the show and the shows poster where you can easily find from the internet. You will also need swiper card from Hacs too.

Page Code is located at: 

[Remote Controller with posters](https://github.com/berkansezer77/home-assistant/blob/main/pages/livetv-with-remote-controller/with-movie-posters)

The example script is : 

```ruby
alias: Start Colony
sequence:
  - service: androidtv.adb_command
    data:
      command: >-
        am start -n com.netflix.ninja/.MainActivity -a
        android.intent.action.VIEW -e amzn_deeplink_data 80077417
    target:
      entity_id: media_player.fire_tv_192_168_1_86
mode: single
icon: mdi:television

``` 
Okay this the script code for Netflix show "Colony". The id for the show is "80077417". You can find the is on the shows main page on Netflix. Just search the Netflix for show "Colony" and when you find it just click. The browser tab should be like this: 

![image](https://user-images.githubusercontent.com/84282504/224344922-6adcc9d3-ec24-4363-9f1d-9ad526faa127.png)

As you can see the show id "80077417"is at the end of the line. Create your script with this id and use it in the above code. 

Hope you enjoy.
