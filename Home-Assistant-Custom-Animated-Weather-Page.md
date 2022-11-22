![image](https://user-images.githubusercontent.com/84282504/203022435-6a19b4c1-0185-4c3d-b30e-b3eda66b2a6c.png)

Custom Weather page with animated icons. 

- Animated weather pictures 

![ezgif-3-8a11ed4948](https://user-images.githubusercontent.com/84282504/203036386-d64ef33c-c196-4584-a91b-da74cb51c534.gif)

![cloudy](https://user-images.githubusercontent.com/84282504/203037600-5a820acb-6089-479d-adb7-8259b1cbe369.gif)

- 4 day forecast displayed

- ability to receive data from your own sensors including the pws. 

- Full dynamic structure

## Before we start, we need some third party tools from Hacs:

- Layout card : https://github.com/thomasloven/lovelace-layout-card

- Button card: https://github.com/custom-cards/button-card

- Mushroom cards: https://github.com/piitaya/lovelace-mushroom

- Stack in card : https://github.com/custom-cards/stack-in-card

- Platinum weather card : https://github.com/Makin-Things/platinum-weather-card

- Card Mod: https://github.com/thomasloven/lovelace-card-mod

You will also need a weather integration for forecast. The one I use is accuweather. For installation you can refer to youtube videos.

- Accuweather installation Youtube: https://www.youtube.com/watch?v=DXehQBgdsHk

After installing all the necessary components just copy and paste below code to your home assistant dashboard and the new page w
ll be ready. 

Page Code : https://github.com/berkansezer77/home-assistant/blob/main/pages/weather-page/page-code

You can download all gifs and icons used in the page plus many extra from below link.
https://www.dropbox.com/s/6aynbjqo3hhe483/weather.zip?dl=0

`        - type: custom:mushroom-chips-card
          chips:
            - type: template
              entity: sensor.dis_ortam_sicaklik
              icon: mdi:weather-partly-cloud
              picture: |
                {% if is_state('weather.colak_ismail_2', 'clear-night') %}
                  /local/png2/weather/ikon/clearnight.png
                {% elif is_state('weather.colak_ismail_2', 'cloudy') %}
                  /local/png2/weather/ikon/cloudy2.png
                {% elif is_state('weather.colak_ismail_2', 'exceptional') %}
                  /local/png2/weather/ikon/exceptional.png
                {% elif is_state('weather.colak_ismail_2', 'fog') %}
                  /local/png2/weather/ikon/fogy2.ico
                {% elif is_state('weather.colak_ismail_2', 'hail') %}
                  /local/png2/weather/ikon/hail2.png
                {% elif is_state('weather.colak_ismail_2', 'lightning') %}
                  /local/png2/weather/ikon/lightning.png
                {% elif is_state('weather.colak_ismail_2', 'lightning-rainy') %}
                  /local/png2/weather/ikon/lightning-rainy.png
                {% elif is_state('weather.colak_ismail_2', 'partlycloudy') %}
                  /local/png2/weather/ikon/partlycloudy2.png
                {% elif is_state('weather.colak_ismail_2', 'pouring') %}
                  /local/png2/weather/ikon/pouring.png
                {% elif is_state('weather.colak_ismail_2', 'rainy') %}
                  /local/png2/weather/ikon/rainy.png
                {% elif is_state('weather.colak_ismail_2', 'snowy') %}
                  /local/png2/weather/ikon/snow.png
                {% elif is_state('weather.colak_ismail_2', 'snowy-rainy') %}
                  /local/png2/weather/ikon/snowy-rainy.png
                {% elif is_state('weather.colak_ismail_2', 'sunny') %}
                  /local/png2/weather/ikon/sunny2.png
                {% elif is_state('weather.colak_ismail_2', 'windy') %}
                  /local/png2/weather/ikon/windy.png
                {% elif is_state('weather.colak_ismail_2', 'windy-variant') %}
                  /local/png2/weather/ikon/windy.png
                {% else %}
                  /local/png/futbol.png
                {% endif %}
              icon_color: amber
              content: '{{ states(''sensor.dis_ortam_sicaklik'')  }}'
              tap_action:
                action: navigate
                navigation_path: hava`