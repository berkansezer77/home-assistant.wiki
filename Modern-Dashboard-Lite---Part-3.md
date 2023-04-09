Okay this part mainly consists buttons that do different things. 

First boolean list used here. 

- input_boolean.notify_home3
- input_boolean.notify_home
- input_boolean.trv_close_open
- input_boolean.notify_home4
- input_boolean.notify_home7
- input_boolean.frigateface_recognize
- input_boolean.trafik_ev_is
- input_boolean.notify_home1
- input_boolean.bedroom_climate_sleep_mode
- input_boolean.vacation
- input_button.alexa_media_player_volume_5
- input_button.alexa_media_player_volume_2
- input_button.zone_leave_home

Every button has different functions and belongs to automations running in the background. 

Sleep - input_boolean.notify_home3

Puts the into slepp mode.

```ruby
alias: "Boolean - Sleep Mode "
description: ""
trigger:
  - platform: state
    entity_id: input_boolean.notify_home3
    to: "on"
  - platform: state
    entity_id: input_boolean.notify_home3
    to: "off"
condition: []
action:
  - choose:
      - conditions:
          - condition: state
            entity_id: input_boolean.notify_home3
            state: "on"
        sequence:
          - delay:
              hours: 0
              minutes: 0
              seconds: 5
              milliseconds: 0
          - service: scene.turn_on
            target:
              entity_id: scene.all_lights_off
            data: {}
          - delay:
              hours: 0
              minutes: 0
              seconds: 5
              milliseconds: 0
          - service: alarm_control_panel.alarm_arm_away
            target:
              entity_id: alarm_control_panel.ha_alarm
            data:
              code: "1234"
          - delay:
              hours: 0
              minutes: 0
              seconds: 3
              milliseconds: 0
          - service: script.turn_on
            data: {}
            target:
              entity_id: script.office_monitor_open
          - delay:
              hours: 0
              minutes: 0
              seconds: 2
              milliseconds: 0
          - service: scene.turn_on
            data: {}
            target:
              entity_id:
                - scene.tv_kapat
          - delay:
              hours: 0
              minutes: 0
              seconds: 2
              milliseconds: 0
          - service: scene.turn_on
            data: {}
            target:
              entity_id: scene.anfi_kapat
          - service: input_boolean.turn_off
            data: {}
            target:
              entity_id: input_boolean.trv_close_open
          - delay:
              hours: 0
              minutes: 0
              seconds: 2
              milliseconds: 0
          - service: input_boolean.turn_on
            data: {}
            target:
              entity_id: input_boolean.notify_home1
          - service: scene.turn_on
            target:
              entity_id: scene.sleep_mode
            metadata: {}
      - conditions:
          - condition: state
            entity_id: input_boolean.notify_home3
            state: "off"
        sequence:
          - service: alarm_control_panel.alarm_disarm
            data:
              code: "1234"
            target:
              entity_id: alarm_control_panel.ha_alarm
          - service: input_boolean.turn_on
            data: {}
            target:
              entity_id: input_boolean.trv_close_open
          - delay:
              hours: 0
              minutes: 0
              seconds: 2
              milliseconds: 0
          - service: input_boolean.turn_off
            data: {}
            target:
              entity_id: input_boolean.notify_home1
    default: []
mode: single

```
2 - Movie Time - input_boolean.notify_home 

When something on Android TV starts playing on certain streaming services, the living room lights will change to movie time. 

A simple automation example for "Netflix on Android TV"

```ruby
alias: Fire TV - Netflix Movie Time
description: ""
trigger:
  - platform: state
    entity_id:
      - media_player.fire_tv_192_168_1_86
    to: playing
    id: "1"
  - platform: state
    entity_id:
      - media_player.fire_tv_192_168_1_86
    to: paused
    id: "2"
condition:
  - condition: state
    state: "on"
    entity_id: input_boolean.notify_home
  - condition: state
    entity_id: media_player.fire_tv_192_168_1_86
    attribute: app_id
    state: com.netflix.ninja
action:
  - choose:
      - conditions:
          - condition: trigger
            id: "1"
        sequence:
          - scene: scene.movie_time
      - conditions:
          - condition: trigger
            id: "2"
        sequence:
          - scene: scene.ambiance
    default: []
mode: single
```
When playing it will activate scene "Movie Time". when paused it will change the lights to ambiance mode by activating "Scene Ambiance". Just create your scenes and use in this automation. 

3) TRV Open - input_boolean.trv_close_open

Changes my TRV controls between 5 - 45. 

```ruby
alias: TRV - All Close (Automation)
description: ""
trigger:
  - platform: state
    entity_id:
      - input_boolean.trv_close_open
    to: "off"
    id: close
  - platform: state
    entity_id:
      - input_boolean.trv_close_open
    to: "on"
    id: open
condition: []
action:
  - choose:
      - conditions:
          - condition: trigger
            id: close
        sequence:
          - service: climate.set_temperature
            data:
              temperature: 5
            target:
              entity_id:
                - climate.salin_bilfen_thermostat
                - climate.salon_arka_sol_termostat
                - climate.sokak_termostat
                - climate.salon_arka_sag_termostat
                - climate.ofis_termostat
                - climate.soyunma_odasi_termostat
                - climate.yatak_odasi_termostat
    default: []
  - choose:
      - conditions:
          - condition: trigger
            id: open
        sequence:
          - service: climate.set_temperature
            data:
              temperature: 45
            target:
              entity_id:
                - climate.salin_bilfen_thermostat
                - climate.salon_arka_sol_termostat
                - climate.sokak_termostat
                - climate.salon_arka_sag_termostat
                - climate.ofis_termostat
                - climate.soyunma_odasi_termostat
                - climate.yatak_odasi_termostat
    default: []
mode: single

```
I control my heating with this chip. You can also automate it to turn off upon leaving your house.

4) Alarm - input_boolean.notify_home4

No need for keypads or anything else. I turn on and off my alarm using this button. 

```ruby
alias: "Boolean - Alarm "
description: ""
trigger:
  - platform: state
    entity_id: input_boolean.notify_home4
    to: "on"
  - platform: state
    entity_id: input_boolean.notify_home4
    to: "off"
condition: []
action:
  - choose:
      - conditions:
          - condition: state
            entity_id: input_boolean.notify_home4
            state: "on"
        sequence:
          - service: alarm_control_panel.alarm_arm_away
            data:
              code: "1234"
            target:
              entity_id: alarm_control_panel.ha_alarm
      - conditions:
          - condition: state
            entity_id: input_boolean.notify_home4
            state: "off"
        sequence:
          - service: alarm_control_panel.alarm_disarm
            target:
              entity_id: alarm_control_panel.ha_alarm
            data:
              code: "1234"
    default: []
mode: single

```
5) Music Follow - input_boolean.notify_home7

My music follows me around the houuse. I use a simple automation for that. 

Let me tell you the layout first. 

I have 5 media players around the house. They are located in 5 seperate rooms. These rooms ara called: 

- Salon 
- Mutfak
- Office 
- Bedroom
- Banyo 

My main goal is for the music playing on Spotify to follow me around the house without my intervention. To achieve this I used Spotcast and Spotify integration on Home Assistant. Both has to be installed on your setup. 

If everything is ready we first create an automation to transfer music to the room we entered. I used motion sensors based on my house in my setup. 

Now an example of my office setup. 

```ruby
alias: Music Follow - Office
description: ""
trigger:
  - type: motion
    platform: device
    device_id: 782eec9f69f73b04bf2171e5ba44b7c9
    entity_id: binary_sensor.hue_motion_sensor_3_motion_3
    domain: binary_sensor
condition: []
action:
  - if:
      - condition: template
        value_template: "{{ not is_state('media_player.everywhere', 'playing') }}"
      - condition: state
        entity_id: media_player.spotify_berkan_sezer
        state: playing
    then:
      - service: spotcast.start
        data:
          force_playback: true
          device_name: Office Dot
  - service: automation.turn_on
    data: {}
    target:
      entity_id:
        - automation.music_follow_salon
        - automation.music_follow_mutfak
        - automation.music_follow_bedroom
        - automation.music_follow_banyo
  - service: automation.turn_off
    data:
      stop_actions: false
    target:
      entity_id: automation.music_follow_office
mode: single

```

A very simple automation. Trigger is motion sensor in my office. When motion is detected the automation will look for 2 conditions. 

1) Is the SPotify media player is playing ? ( this is because I don't want the music to be on all time when I entered the room. It should only function when I am listening music on Spotify. 
2) Is the media player everywhere is currently playing ? Media Player everywhere is a player where I created on Alexa app. It plays the song on all over the house Alexa players if activated. I put this condition because I don't want the music to play in only one room at a time while playing the whole house. 

For example I have an automation for arrival to home between 12:00pm and 20:00pm. When I arrive media_player.everywhere is playing music on whole house to welcome me. But if the condition I mentioned above were not there, the music playing in the whole house would switch to a single room as soon as I entered a room after entering the house.

So when two conditions are met now Spotcats will start the music on "Office Dot" which is my media player in the area office. Thirdly the automation will turn on the music follow automation for other rooms and as a final step it will turn off the automation itself. 

So a little explanation here. 

I have 5 separate automations for 5 separate rooms. As in the office automation in the example, when I enter this room, the automations in the other rooms are activated and the office automation is turned off. There is a very important reason for this. If the office automation does not  turn itself off after turning on the music, this time it tries to turn on the music again when it detects motion in the room, and this creates a split second pause on the media player. So after the Office automation is turned off, whenever we enter some other room it will activate again and will be waiting motion for transfering the music. 

Since I may not want this music tracking system to work some times, I connected it to a button to turn it off. Of course, I do this with an automation method. "input_boolean.notify_home7" is used for this purpose and the automation is. 

```ruby
alias: Boolean - Music Follow
description: ""
trigger:
  - platform: state
    entity_id: input_boolean.notify_home7
    to: "on"
  - platform: state
    entity_id: input_boolean.notify_home7
    to: "off"
condition: []
action:
  - choose:
      - conditions:
          - condition: state
            entity_id: input_boolean.notify_home7
            state: "on"
        sequence:
          - service: automation.turn_on
            target:
              entity_id:
                - automation.music_follow_banyo
                - automation.music_follow_bedroom
                - automation.music_follow_mutfak
                - automation.music_follow_office
                - automation.music_follow_salon
            data: {}
      - conditions:
          - condition: state
            entity_id: input_boolean.notify_home7
            state: "off"
        sequence:
          - service: automation.turn_off
            target:
              entity_id:
                - automation.music_follow_banyo
                - automation.music_follow_bedroom
                - automation.music_follow_mutfak
                - automation.music_follow_office
                - automation.music_follow_salon
            data:
              stop_actions: true
    default: []
mode: single

```

6) Face Recognition. 

This is a very complex subject. I am using face recognition on my house. It helps me to unlock my door key while entering the house. I am running the system on a seperate machine with docker and seperate version of Home Assistant. The connection is done with "Remote Home Assistant" integration. I will make a detailed explanation of this later. 

7) Traffic Mode

