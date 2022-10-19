![image](https://user-images.githubusercontent.com/84282504/196706176-fc3780e6-c96d-4d15-98ba-cfcc60b03cfd.png)

## What to wear at home


This feature shows you with photos about what you should wear at home based on the temperature. It has a dynamic structure and the photo suggestions change according to the temperature value in the house. It also measures the house temperature when you arrive at home and with the help of an automation,  it sends you clothing suggestions with photo examples via telegram. 

![image](https://user-images.githubusercontent.com/84282504/196709397-be5150ec-d7a0-4c54-93cf-21f285f36668.png)

Before we begin we need some third party tools from HACS. 

- Card Mod: https://github.com/thomasloven/lovelace-card-mod
- Layout Card: https://github.com/thomasloven/lovelace-layout-card
- Stack in Card - https://github.com/custom-cards/stack-in-card
- Mushroom Cards: https://github.com/piitaya/lovelace-mushroom
- Mini Graph Card : https://github.com/kalkih/mini-graph-card

If you also want to receive the photos from telegram automatically you will also have to install telegram integration for Home Assistant.

So after having everything we need we first start with generating a auto house temperature.

As in my example I have 7 Philips hue temperature sensors in my house. They are settled in different parts of the house. Each measuring the temperature of the room it is in. The first thing we need to do is create a new sensor that will take an average of all these temperature sensors. Just copy and paste above code to your configuration.yaml. (If you have already seperated your sensor.yaml then copy the code into there).

`- platform: template
  sensors:
    genel_sicaklik_kusuratsiz:
      value_template: >-
        {% set livingroom = states('sensor.hue_motion_temp_salon') | float(0) %}
        {% set kitchen = states('sensor.hue_motion_temp_mutfak') | float(0) %}
        {% set bedroom = states('sensor.hue_motion_temp_yatak_odasi') | float(0) %}
        {% set office = states('sensor.hue_motion_temp_ofis') | float(0) %}
        {% set dressingroom = states('sensor.hue_motion_temp_soyunma_odasi') | float(0) %}
        {% set bathroom = states('sensor.hue_motion_temp_banyo') | float(0) %}
        {% set antre = states('sensor.hue_motion_antre') | float(0) %}        
        {{ ((livingroom + kitchen + bedroom + office + dressingroom + bathroom + antre) / 7) | round(0, default=0) }}        `

Here is the code that I use for taking an average of all my 7 temperature sensors. If you have less just delete the lines, for example if you have only 3 sensors you can edit the code like this: 

`- platform: template
  sensors:
    genel_sicaklik_kusuratsiz:
      value_template: >-
        {% set livingroom = states('sensor.hue_motion_temp_salon') | float(0) %}
        {% set kitchen = states('sensor.hue_motion_temp_mutfak') | float(0) %}
        {% set bedroom = states('sensor.hue_motion_temp_yatak_odasi') | float(0) %}      
        {{ ((livingroom + kitchen + bedroom) / 3) | round(0, default=0) }} `

As you can see the last line consist of the 3 listed sensors and it is divided by 3. If you have 4 you have to divide to 4.

So save it and restart you Home Assistance instance. After reboot you can see a new entity with the name "sensor.genel_sicaklik_kusuratsiz" has been created.

Temperature values ​​have been rounded to make automations easier. In other words, a temperature value of 21.6 will be shown as 22 in this newly created sensor.

After that now you have to find png files for the clothes pictures. You can create your own ones but I suggest you to use pngegg.com. The site is completely free and have tons of png files up to your like. Just search whatever you like. For example just write down sweater into search bar and download the files you like. 

For the next step we need a boolean to show more pictures on the page. On my current code normally 2 suggested clothes photo are being shown. But with the help of the boolean, when it is turned on, a third photos is being shown on the page. Just create your boolean from the helpers page. If you copy the code directly just name the boolean "giyim" while creating. The outcome will be "input_boolean.giyim"

![image](https://user-images.githubusercontent.com/84282504/196719044-17274920-dbed-42e8-8d29-5002ba0eb29b.png)

Now just copy the page code into an empty page. The code link is: 

- Page code: https://github.com/berkansezer77/home-assistant/blob/main/pages/what-to-wear/page-code.yaml

After pasting just change the png names with the names you have downloaded from pngegg. 

The page also consists of room temperature At the bottom of the page, you can see the temperature values ​​in your home together and separately. So this from this page you can also check the temperature values of the house seperately. In my example I have also added my outside temperature as well. So briefly every single temperature sensors are located in one single page using "Mini-Graph" card.

Finally you can also receive photos of the clothings when you arrive home. Whenever you are in home circle, the automation check the home temperature and send you the appropriate clothings via telegram with the little information about your total home temperature and minumum and maximum temperature zones with the names. 

 