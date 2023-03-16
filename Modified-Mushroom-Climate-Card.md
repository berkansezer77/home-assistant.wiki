_**If you like you can support my work.**_

<a href="https://www.buymeacoffee.com/berkansezer" target="_blank"><img src="https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png" alt="Buy Me A Coffee" style="height: 41px !important;width: 174px !important;box-shadow: 0px 3px 2px 0px rgba(190, 190, 190, 0.5) !important;-webkit-box-shadow: 0px 3px 2px 0px rgba(190, 190, 190, 0.5) !important;" ></a> 

# Custom climate card for Home Assistant

![2](https://user-images.githubusercontent.com/84282504/223100011-c19f5a04-8fa3-42d4-9406-9d1e8b88f3ea.gif)

![image](https://user-images.githubusercontent.com/84282504/223100132-7efb4a7a-60ec-4844-842c-5081c3d0c09d.png)

![image](https://user-images.githubusercontent.com/84282504/223100193-00c04407-fe36-405f-a2c2-6aa3d07321d1.png)


# Page Properties:

- Shows the temperature
- You can add room photo or icon
- Card is glowing in red if the heater (or any other device) is working. In my example 5 degrees is the minumum so it means its turned off.
- Can comment on room temperature. For example, as you can see in my picture, the word “Not Bad” appears for the current room temperature. Comments are dynamic and changes according to room temperature.
- This card was made for the honeycombs in my house, but with a little adjustment, it can be used in air conditioners or any other climate devices. I have also added swipe card so that you can even add additional info as a second card in this area.
- I have also added swipe card so that you can even add additional info as a second card in this area.

![image](https://user-images.githubusercontent.com/84282504/223100550-a1bab693-6bf1-4366-a453-0b4558ae10ec.png)

- Open windows check option. If the windows are open while the thermostat are working, a window icon will appear and the red glowing light will turn into white indicating that there is a window open in the room.

![image](https://user-images.githubusercontent.com/84282504/223102361-a3734bfc-3449-43f2-ad5f-6738b649a4da.png)

## Before we start, we need some third party tools from Hacs:

- Mushroom cards: https://github.com/piitaya/lovelace-mushroom
- Swipe card: https://github.com/bramkragten/swipe-card
- Vertical Stack in Card: https://github.com/ofekashery/vertical-stack-in-card
- Card Mod: https://github.com/thomasloven/lovelace-card-mod

## Code: 

https://github.com/berkansezer77/home-assistant/blob/main/pages/climate-card/pagecode

Note: every multimedia file used in this card are located at : 

https://github.com/berkansezer77/home-assistant/tree/main/pages/climate-card


