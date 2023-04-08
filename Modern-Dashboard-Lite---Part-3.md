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