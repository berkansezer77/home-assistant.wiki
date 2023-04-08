![image](https://user-images.githubusercontent.com/84282504/230714841-6068dc6f-8f36-4544-9cb3-f140017b977b.png)

Let's go step by step again. 

Line 5: I used a conditional card with a boolean again. Mainly this section is divided into 2 sections. 

Spotify and TV 

To activate one of the 2 sections I used booleans. 

For Spotify "input_boolean.modern_dashboard_spotify" and for TV "input_boolean.modern_dashboard_tv"(Line 889) has been used. 

Line 5. is where we see the "dog icon" This is the first icon seen when page is loaded. It needs 2 conditions first spotify should not be running and spotify boolean should be turned on. 

"input_boolean.modern_dashboard_simple_version_spotify_update_status" controls the status of spotify through an automation. If spotify is playing something this boolean turns on. If nothing is playing it turns off. The automation is easy to create: 

```ruby
alias: Modern Dashboard Simple Version - Spotify Update Status
description: ""
trigger:
  - platform: template
    id: "on"
    value_template: "{{ is_state('media_player.spotify_berkan_sezer', 'playing') }}"
  - platform: template
    value_template: >-
      {{ is_state('media_player.spotify_berkan_sezer', 'idle') or
      is_state('media_player.spotify_berkan_sezer', 'unavaliable') or
      is_state('media_player.spotify_berkan_sezer', 'standby') or
      is_state('media_player.spotify_berkan_sezer', 'paused') }}
    id: "off"
condition: []
action:
  - choose:
      - conditions:
          - condition: trigger
            id: "on"
        sequence:
          - service: input_boolean.turn_on
            data: {}
            target:
              entity_id: >-
                input_boolean.modern_dashboard_simple_version_spotify_update_status
      - conditions:
          - condition: trigger
            id: "off"
        sequence:
          - service: input_boolean.turn_off
            data: {}
            target:
              entity_id: >-
                input_boolean.modern_dashboard_simple_version_spotify_update_status
    default: []
mode: single
```

So "input_boolean.modern_dashboard_simple_version_spotify_update_status" was the first condition we used. Second condition was "input_boolean.modern_dashboard_spotify". Remember I used 2 booleans in this section, one for tv and one for spotify. So if the spotify is on tv should be off. This is achieved by another automation. 

![image](https://user-images.githubusercontent.com/84282504/230715872-0785a3d3-66d4-4896-b5c6-b1da92774a4c.png)

```ruby
alias: Modern Dashboard - Booleans - Vitrin
description: ""
trigger:
  - platform: state
    entity_id:
      - input_boolean.modern_dashboard_spotify
    to: "on"
    id: Spotify
  - platform: state
    entity_id:
      - input_boolean.modern_dashboard_tv
    to: "on"
    id: TV
condition: []
action:
  - choose:
      - conditions:
          - condition: trigger
            id: Spotify
        sequence:
          - service: input_boolean.turn_off
            data: {}
            target:
              entity_id:
                - input_boolean.modern_dashboard_tv
      - conditions:
          - condition: trigger
            id: TV
        sequence:
          - service: input_boolean.turn_off
            data: {}
            target:
              entity_id:
                - input_boolean.modern_dashboard_spotify
mode: single
```

Super simple. With this method you can have multiple sections in one area. When we click spotify button the tv section will be turned off and only Spotify section will be shown.

Okay now Spotify section in itself has 3 main parts. 

1) The animated dog icon : 

![image](https://user-images.githubusercontent.com/84282504/230716011-486fc3fc-96bd-43d5-901b-b99f516b4ca8.png)

2) The media player when spotify is playing something : 

![image](https://user-images.githubusercontent.com/84282504/230716024-ad9a284f-9e3c-436b-b939-a81f32d8b680.png)

3) Room cards which is affected by motion : 

![image](https://user-images.githubusercontent.com/84282504/230716041-9eb0e53e-28e7-4d6f-8b7c-19aeabd90a8c.png)



