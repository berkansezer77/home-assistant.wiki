## If you like you can support my work.
<a href="https://www.buymeacoffee.com/berkansezer" target="_blank"><img src="https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png" alt="Buy Me A Coffee" style="height: 41px !important;width: 174px !important;box-shadow: 0px 3px 2px 0px rgba(190, 190, 190, 0.5) !important;-webkit-box-shadow: 0px 3px 2px 0px rgba(190, 190, 190, 0.5) !important;" ></a> If you like you can support my work.
# A custom Spotify page coded by Berkan Sezer. 

# ![image](https://user-images.githubusercontent.com/84282504/201356400-3db02104-66ea-437d-a2ca-0893cd4ec706.png)

## [Watch it on Youtube](https://www.youtube.com/watch?v=L27g9BzV-QU)

# Page Properties: 

- Exclusively designed for Spotify control. 
- Media Art Work automatically appears at the top of the page while listening. 
- Media players are listed as buttons below the image and with a single click you can easily transfer songs between them.
- Music follow integration are also implemented. Spotify music follows you around the house automatically. It can also be turned off with a simple button.
- There is a hidden feature under the Spotify logo. When you press it, the music starts on the last motion detected rooms media player. Also you can use "Play" button to activate music based on room presence
- Force start will be implemented if nothing was playing at the moment.
- Media controls are located at the bottom of the page.
- You can track total time listening Spotify for the past month in numbers.
- Developed on the basis of Echo devices but you can also use any other media player type. 
- One Media player controls all others
- Spotify playlists are also displayed in the page and with a simple click you can start listening right away on your media player.
- With a click to "Everywhere" button, you can transfer the song to all of your Spotify Connect devices. 

### Before we start, we need some third party tools from Hacs: 

- Stack in card :  https://github.com/custom-cards/stack-in-card
- Layout card : https://github.com/thomasloven/lovelace-layout-card
- Button card: https://github.com/custom-cards/button-card
- Mushroom cards: https://github.com/piitaya/lovelace-mushroom
- Swipe card: https://github.com/bramkragten/swipe-card
- Spotify card: https://community.home-assistant.io/t/spotify-lovelace-card/103525
- Mini Media Player : https://github.com/kalkih/mini-media-player
- Spotcast: https://github.com/fondberg/spotcast
- Card Mod: https://github.com/thomasloven/lovelace-card-mod

We also need Spotify integration naturally 

- Spotify : https://www.home-assistant.io/integrations/spotify/

To use it with your amazon devices you will also need Alexa Media Player integration:

 - Alexa Media Player: https://github.com/custom-components/alexa_media_player

Ok we are all set. 

Now here is the page code : 

https://github.com/berkansezer77/home-assistant/blob/main/pages/spotify/page-code

Just copy and paste the code to custom 

Wallpaper link: 

https://github.com/berkansezer77/home-assistant/blob/main/pages/spotify/view.png

To install the wallpaper go to three dots at the upper right corner and click "Edit Dashboard". Then choose Raw configuration editor. Views: and below are your dashboard page codes. 

![image](https://user-images.githubusercontent.com/84282504/201369436-e3ced8a1-9f88-47d3-a620-a53baf374d4e.png)

Paste the code just like in the above picture. Beware that wallpaper should be place inside your local directory. 

So lets start explaning from with the help of pictures. 

![image](https://user-images.githubusercontent.com/84282504/201369813-0ebaf487-f4f2-4bcb-a165-357533043c8d.png)

This art work comes with the help of media player. You don't have to do anything. If you have came this far I assume you have already installed it. The code is ready. I used a conditional card with a boolean named "input_boolean.spotify_idle_or_paused". This is for mini media player to appear only when Spotify status is "Playing". When nothing else is playing the screen should look like this: 

![image](https://user-images.githubusercontent.com/84282504/201370633-3ad61196-289a-4dd5-849f-d06f190db7cf.png)

So in order to that we need an automation where it will turn on "input_boolean.spotify_idle_or_paused" when something is playing on Spotify. And It will also turn the boolean off when Spotify status is "idle" or "Paused".

So here is our first automation 👍 

https://github.com/berkansezer77/home-assistant/blob/main/pages/spotify/spotify-idle-or-paused-automation

Now we are good to go. Whenever spotify plays the boolean will become active and mini media player with the art work will appear. 

## HISTORY STATS
Now second part 

![image](https://user-images.githubusercontent.com/84282504/201371525-4be0880b-7292-419f-ba95-795b65c3bfb1.png)

This is the second part. It counts the time you have listened Spotify. 

The good thing about this is that it doesn't matter where you listen to. Even if you listen at home, in the car or on your phone, you can see your full listening statistics thanks to the Spotify api.

So there are two steps to achieve this : 

1) first create a template switch for spotify track. Copy the code down below to your configuration.yaml

Link : https://github.com/berkansezer77/home-assistant/blob/main/pages/spotify/template-switch

As you can see my spotify media player is "media_player.spotify_berkan_sezer". Yours will be different just search from entities. 

Save the page and restart home assistant 

2) Now we have our spotify button ready. It will be on whenever Spotify is playing and it will turn off as soon as you pause music. Now lets track the usage time. 

Copy the below code to your configuration.yaml (or sensor.yaml if you have divided it)

https://github.com/berkansezer77/home-assistant/blob/main/pages/spotify/history-stats

save your file and restarts your home assistant instance again. 

Ok now here is a little translation:

- Günlük: Daily 
- Haftalık: Weekly 
- Aylık: Monthly 

Important Note: If you want to keep track of your monthly Spotify you have to set recorder option to 32 days. Normally Home Assistant just saves 10 days of data and after that it deletes the old files. More info on : 

https://www.home-assistant.io/integrations/recorder/

Now after restart you should have a new sensor named "spotify_usage_aylik_convert". This is the sum of total time you have listened Spotify.

 
![image](https://user-images.githubusercontent.com/84282504/201389192-f32c2d70-aaac-48dc-a591-ba371358fb75.png)

Now these buttons are the actual media players in my house. When I click on them, the currently playing song is transferred to the relevant media player. I am using Spotcast to achieve this. 

![image](https://user-images.githubusercontent.com/84282504/201389642-f496b739-338c-42b5-9ef3-ace69ab20511.png)

As you can see in the code all you have to do is to change device name of your player. To find the appropriate device name go to your spotify app on your phone, click Spotify connect button and there you will see the device names. If you don't see any then it means you haven't registered any to your spotify connect. Amazon echo devices automatically support Spotify. All you have to do is to link your Amazon account with Alexa from Alexa app.

![image](https://user-images.githubusercontent.com/84282504/201390230-bf53c621-b8c9-4d39-a7be-2cfb3cd3a79f.png)

One little note. Only for FireTv I am using a different method. Again all you have to fill is the name of the spotify account and the name of your Firetv on spotify connect.

![image](https://user-images.githubusercontent.com/84282504/201392192-3624324d-0a62-4511-9fc6-e141f6694ed6.png)

As you can see, whichever media player is playing music, its color becomes active. In this current example "Office" media player was playing music. 

# ## SECOND LINE

![image](https://user-images.githubusercontent.com/84282504/201392816-cf9cbe4b-1960-41b4-b477-c2c9f8eb9741.png)

Everywhere is a media player function to play music in all over the house meaning at the same time with other media players.

## ROOM PRESENCE

The page I created is focused on forcing the music to play even if nothing is playing in the background. Due to the spotify api when nothing is played for a long time you can not start the music unless you use spotify app. But I have a method. I am using force start function on any media player buttons you pressed. And also there is a "play" button which works on the basis of room presence. This means that the music plays in the last room you were in. 
I am using a boolean named "input_boolean.spotify_play_last_motion_room" to call this function.

Here is the automation : 

https://github.com/berkansezer77/home-assistant/commit/1411278702933a49aaafe539f2365fddd3262729

The only think you have to change in the automation is the name of motion sensors 

![image](https://user-images.githubusercontent.com/84282504/201395025-672e5616-478a-4fbf-8fa7-e97b1cdb8f98.png)

As you can see in the example when boolean is activated if the last movement was in office, it activates office media player which is an echo dot and starts to play my Turkish playlist from Spotify on Office Echo Dot. 

But where is the last movement detected ? 

We need to create a template for this. But first group your motion sensors around the house. In my example I have 7 hue motion sensors. For that go to entities >helpers> create helper >group and binary sensor group. Choose your sensors that you want to add. After that "binary_sensor.hue_motion_sensor" is being created. 

now go to configuration.yaml (or sensor.yaml if you have divided) and copy paste below code 

https://github.com/berkansezer77/home-assistant/blob/main/pages/spotify/last-sensor-motion-template

Restart Home assistant and your new sensor should appear as "sensor.last_motion"

Now everything is set and you can press and play music in the room where you are present. But please beware that this will only be efficient if you ara alone in the house. Because this new sensors picks up last signal it wont be useless if there is more then one person in the house. 

# MUSİC FOLLOW

Okay you have started spotify but would it be nice if the musics follows you around the house ? Yes you can do that too with the help of sensors and you don't need fancy and expensive media players for that. All you need is some automations. 

Here is the link :  

https://github.com/berkansezer77/home-assistant/blob/main/pages/spotify/music-follow-automation

This automation is for my Bedroom. Basically if I enter the room while spotify is playing it transfers the music to my bedroom echo and continues in there unless I enter in any other room. At the end of the automation it closes the automation. This is for preventing the automation to repeat itself everytime sensor picks movement. This causes the music to pause for a second and it is annoying. I have 4 rooms equipped with Alexa so I need 4 automations for each room. Each room, when movement is detected should first activate other rooms(because it was deactivated when we first entered) so that next time it should function correctly. 

So this automation is also connected to a boolean so that I can turn it on and off anytime I want music to flow around the house. So to do that I used a boolean named "input_boolean.notify_home7" and with another automation I connected to button named Music. 

https://github.com/berkansezer77/home-assistant/blob/main/pages/spotify/boolean-music-follow

So after that with a single button you can activate music follow around the your house.

# UPDATE

Now there is a slight problem with Alexa media player integration. Sometimes it does not update media player status. So even when the player is playing it might be seem as in "standby" status. Showing wrong status updates will ruin my design and some functions might not work. I have opened a ticket for that but for now as a temporary solution I have created an automation to update media players and spotify in every 5 seconds. 

https://github.com/berkansezer77/home-assistant/blob/main/pages/spotify/media-player-force-updates

And also connected this to boolean named "input_boolean.spotify_page_update_media_players" 

https://github.com/berkansezer77/home-assistant/blob/main/pages/spotify/boolean-update

With this status changes won't be a problem anymore and the page will function correctly. 

For the media control card I used mushroom media player card and added spotify media player as an entity. With that media player card can control every media player in the house when spotify is being played. 

![image](https://user-images.githubusercontent.com/84282504/201409434-2caecac1-6f91-41c4-a5d0-9706dfc2cd9b.png)

So finally I have also added remote controls for tv or amplfier or any other remote device at your home. You can customize this part into your liking or if you want you compeletely remove. 

I hope you enjoy it. Have fun. 

Final Note: I know that I could combine some automations into one or use templates but I wanted the things to run separately and didn't use much templates for everyone to install this page into their dashboard.
