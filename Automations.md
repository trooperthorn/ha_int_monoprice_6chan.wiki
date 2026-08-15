

Automations: Activate Google Chromecast Audio to notify the user which zone they want to activate:

```yaml
alias: 'Audio: Ask for Monoprice Zone'
triggers:
  - entity_id: media_player.media_closet_speaker
    to: playing
    trigger: state
actions:
  - action: notify.mobile_app_sean_pixel_8_pro
    data:
      title: Audio Started
      message: The Media Closet Speaker is casting. Which zone should turn on?
      data:
        actions:
          - action: ROUTE_ZONE_1
            title: Kitchen
          - action: ROUTE_ZONE_2
            title: Garage
          - action: ROUTE_ALL
            title: All Zones
  - alias: Wait for response
    wait_for_trigger:
      - event_type: mobile_app_notification_action
        event_data:
          action: ROUTE_ZONE_1
        trigger: event
      - event_type: mobile_app_notification_action
        event_data:
          action: ROUTE_ZONE_2
        trigger: event
      - event_type: mobile_app_notification_action
        event_data:
          action: ROUTE_ALL
        trigger: event
    timeout: '00:05:00'
    continue_on_timeout: false
  - choose:
      - conditions:
          - condition: template
            value_template: '{{ wait.trigger.event.data.action == ''ROUTE_ZONE_1'' }}'
        sequence:
          - action: media_player.turn_on
            data: {}
            target:
              entity_id: media_player.mono_zone_za
          - data:
              source: Stream Audio Casting
            action: media_player.select_source
            target:
              entity_id: media_player.mono_zone_za
      - conditions:
          - condition: template
            value_template: '{{ wait.trigger.event.data.action == ''ROUTE_ZONE_2'' }}'
        sequence:
          - action: media_player.turn_on
            data: {}
            target:
              entity_id: media_player.monoprice_garage_right
          - data:
              source: Stream Audio Casting
            action: media_player.select_source
            target:
              entity_id: media_player.monoprice_garage_right
      - conditions:
          - condition: template
            value_template: '{{ wait.trigger.event.data.action == ''ROUTE_ALL'' }}'
        sequence:
          - target:
              entity_id:
                - media_player.monoprice_zone_1
                - media_player.monoprice_zone_2
                - media_player.monoprice_zone_3
            action: media_player.turn_on
          - target:
              entity_id:
                - media_player.monoprice_zone_1
                - media_player.monoprice_zone_2
                - media_player.monoprice_zone_3
            data:
              source: Stream Audio Casting
            action: media_player.select_source
mode: restart
```


Turn off After 15 minutes idle

```yaml
alias: 'Audio: Turn Off Monoprice Zones on Idle'
description: Turns off all Monoprice zones if the casting speaker is idle for 15 minutes.
mode: restart
triggers:
  - trigger: state
    entity_id: media_player.media_closet_speaker
    to:
      - 'idle'
      - 'paused'
      - 'off'
    for:
      minutes: 15
actions:
  - action: media_player.turn_off
    target:
      entity_id:
        # Include all entities referenced in your routing automation
        - media_player.mono_zone_za
        - media_player.monoprice_garage_right
        - media_player.monoprice_zone_1
        - media_player.monoprice_zone_2
        - media_player.monoprice_zone_3
```