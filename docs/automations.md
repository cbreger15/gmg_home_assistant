# Cooking automations

Five automations for a long cook, ready to paste into `automations.yaml`:

1. **Stall monitor** -- tells you when the brisket has plateaued and is ready to wrap.
2. **Hold, then shut down** -- when probe 1 reaches its target, holds at 150°F for 45 minutes, then turns the grill off unless someone has taken over.
3. **Flameout** -- turns the grill off if it has reported no fire for a minute while set to heat and below 130°F. A real flameout more likely shows as the grill trying to relight, which number 5 watches for; see [what these can and cannot do](#what-these-can-and-cannot-do).
4. **Possible grease fire** -- turns the grill off and sends a critical alert on a sudden temperature spike above 400°F.
5. **Fire not lighting** -- sends a critical alert when the grill has been trying to light for 30 minutes and is still below 130°F: an ignition that failed, or a relight after a flameout that isn't taking. It only alerts, and the grill keeps trying.

Every shutdown (numbers 2 to 4) is checked. If the grill doesn't read as off within 90 seconds, the automation sends the command again and tells you.

**Every temperature here is in °F.** The automations assume Home Assistant's unit system is US customary (**Settings → System → General**). On a metric system, Home Assistant reads and sets the grill in °C, so every number below is wrong. The hold alone would set the grill to 150°C (302°F).

They use the entity IDs from the author's grill. Yours follow your device's name and area:
check **Settings → Devices & services → Entities** and search for your grill.

| What | Entity ID below |
| --- | --- |
| The grill | `climate.green_mountain_grill_gmg12272191` |
| Probe 1 temperature | `sensor.green_mountain_grill_gmg12272191_probe_1_temperature` |
| Probe 1 target | `number.green_mountain_grill_gmg12272191_probe_1_target_temperature` |
| Fire Active (3.3.0) | `binary_sensor.patio_gmg_smoker_fire_active` |
| Probe 1 Estimated Finish Time (3.3.0) | `sensor.patio_gmg_smoker_probe_1_estimated_finish_time` |
| Probe 1 rate (the helper below) | `sensor.gmg_probe_1_rate` |
| Your phone | `notify.mobile_app_chris_iphone` |

The syntax is Home Assistant 2024.10 or later (`triggers:` / `actions:`).

## Before you start: the probe 1 rate helper

The stall monitor needs probe 1's rate of rise in °F per hour. Create it once:

1. **Settings → Devices & services → Helpers → Create helper → Derivative sensor**
2. Fill in:
   - **Name:** `GMG Probe 1 Rate` (this makes `sensor.gmg_probe_1_rate`)
   - **Input sensor:** `sensor.green_mountain_grill_gmg12272191_probe_1_temperature`
   - **Precision:** `1`
   - **Time window:** `00:15:00`
   - **Metric prefix:** leave it empty
   - **Time unit:** Hours
   - **Max sub-interval:** `00:01:00`

   With the time window set, the rate is averaged over the last 15 minutes. The max sub-interval makes the helper recalculate at least once a minute, so a long flat stretch still pulls the rate down.

   The grill reports whole degrees. A single 1°F step reads as about 4°F an hour for the 15 minutes it spends in the window. So the stall monitor's "under 2°F an hour for 15 minutes" works out to about half an hour without a one-degree rise.

## The automations

```yaml
# 1. STALL MONITOR
- id: gmg_brisket_stall
  alias: "GMG: Probe 1 has stalled"
  description: >-
    Probe 1 is past 145°F and its rate has stayed under 2°F an hour for 15
    minutes: the stall. Wrapping pushes through it. One alert every 4 hours
    at most.
  mode: single
  triggers:
    - trigger: numeric_state
      entity_id: sensor.gmg_probe_1_rate
      below: 2
      for: "00:15:00"
  conditions:
    - condition: state
      entity_id: climate.green_mountain_grill_gmg12272191
      state: heat
    - condition: numeric_state
      entity_id: sensor.green_mountain_grill_gmg12272191_probe_1_temperature
      above: 145
    # Not on a finished probe. A finished piece of meat sits at or above its
    # target and reads "stalled" for as long as the grill keeps it warm: the
    # 45-minute hold, and up to 12 hours after someone takes over. So probe 1
    # must be below its target (or have none), and that target must not have
    # been announced this cook. The announced record is optional:
    # sensor.grill_probe_1_announced_target (the target, with an announced_at
    # attribute) and sensor.grill_cook_started, from the author's own
    # configuration. Without them only the first half applies.
    - alias: "Probe 1 is not finished: below its target, and that target not announced"
      condition: template
      value_template: >-
        {% set target = states('number.green_mountain_grill_gmg12272191_probe_1_target_temperature') | float(0) %}
        {% set temp = states('sensor.green_mountain_grill_gmg12272191_probe_1_temperature') | float(0) %}
        {% set rec = 'sensor.grill_probe_1_announced_target' %}
        {% set said_at = state_attr(rec, 'announced_at') | as_datetime(none) %}
        {% set cook = states('sensor.grill_cook_started') | as_datetime(none) %}
        {% set announced = states(rec) | float(-1) == target
             and said_at is not none
             and (cook is none or said_at >= cook) %}
        {{ (target <= 0 or temp < target) and not announced }}
    - alias: "Not again within 4 hours: a failed poll re-arms the trigger"
      condition: template
      value_template: >-
        {{ this.attributes.last_triggered is none
           or now() - this.attributes.last_triggered > timedelta(hours=4) }}
  actions:
    - action: logbook.log
      data:
        name: GMG smoker
        entity_id: sensor.green_mountain_grill_gmg12272191_probe_1_temperature
        message: >-
          stalled at
          {{ states('sensor.green_mountain_grill_gmg12272191_probe_1_temperature') }}°F,
          rising {{ states('sensor.gmg_probe_1_rate') }}°F/h
    - action: notify.mobile_app_chris_iphone
      data:
        title: "Brisket has stalled"
        message: >-
          Probe 1 is holding at
          {{ states('sensor.green_mountain_grill_gmg12272191_probe_1_temperature') }}°F
          and rising only {{ states('sensor.gmg_probe_1_rate') }}°F an hour.
          It's ready to wrap.
        data:
          push:
            sound:
              name: default
          tag: gmg_stall

# 2. HOLD, THEN SHUT DOWN
- id: gmg_probe_1_hold_then_shutdown
  alias: "GMG: Probe 1 done - hold at 150°F, then shut down"
  description: >-
    When probe 1 reaches its target, drop the grill to its 150°F floor. If
    it is still heating at 150°F 45 minutes later, nobody has stepped in, so
    turn it off. If someone has, leave the grill alone and keep running until
    it is turned off, so each cook gets one hold.
  mode: single
  max_exceeded: silent
  triggers:
    - trigger: template
      value_template: >-
        {% set temp = states('sensor.green_mountain_grill_gmg12272191_probe_1_temperature') | float(0) %}
        {% set target = states('number.green_mountain_grill_gmg12272191_probe_1_target_temperature') | float(0) %}
        {{ target > 0 and temp >= target }}
  conditions:
    - condition: state
      entity_id: climate.green_mountain_grill_gmg12272191
      state: heat
  actions:
    - alias: "Phase 1: drop to the 150°F holding floor"
      action: climate.set_temperature
      continue_on_error: true
      target:
        entity_id: climate.green_mountain_grill_gmg12272191
      data:
        temperature: 150
    - alias: "Check that the grill took it"
      wait_template: >-
        {{ state_attr('climate.green_mountain_grill_gmg12272191', 'temperature') | float(0) == 150 }}
      timeout: "00:01:30"
      continue_on_timeout: true
    - if:
        - alias: "It didn't"
          condition: template
          value_template: "{{ not wait.completed }}"
      then:
        - action: logbook.log
          data:
            name: GMG smoker
            entity_id: climate.green_mountain_grill_gmg12272191
            message: "probe 1 reached its target, but the grill didn't take 150°F; not holding"
        - action: notify.mobile_app_chris_iphone
          data:
            title: "Probe 1 is done - the grill didn't drop to 150°F"
            message: >-
              Probe 1 reached
              {{ states('sensor.green_mountain_grill_gmg12272191_probe_1_temperature') }}°F,
              but the grill is still set to
              {{ state_attr('climate.green_mountain_grill_gmg12272191', 'temperature') }}°F.
              It won't be turned off automatically.
            data:
              push:
                interruption-level: time-sensitive
                sound:
                  name: default
              tag: gmg_hold
        - alias: "One hold per cook: wait for the grill to be turned off"
          wait_template: "{{ is_state('climate.green_mountain_grill_gmg12272191', 'off') }}"
          timeout: "12:00:00"
        - stop: "The grill didn't take the holding setpoint"
    - action: logbook.log
      data:
        name: GMG smoker
        entity_id: climate.green_mountain_grill_gmg12272191
        message: "probe 1 reached its target; holding at 150°F for 45 minutes"
    - action: notify.mobile_app_chris_iphone
      data:
        title: "Probe 1 is done - holding at 150°F"
        message: >-
          Probe 1 reached
          {{ states('sensor.green_mountain_grill_gmg12272191_probe_1_temperature') }}°F
          (target {{ states('number.green_mountain_grill_gmg12272191_probe_1_target_temperature') }}°F).
          The grill is holding at 150°F and turns off in 45 minutes unless you
          change the setpoint.
        data:
          push:
            sound:
              name: default
          tag: gmg_hold
    - alias: "Phase 2: hold for 45 minutes"
      delay: "00:45:00"
    - alias: "Wait out a failed poll, for up to 10 minutes"
      wait_template: >-
        {{ states('climate.green_mountain_grill_gmg12272191') not in ['unavailable', 'unknown'] }}
      timeout: "00:10:00"
      continue_on_timeout: true
    - alias: "Phase 3: shut down, unless someone took over"
      if:
        - condition: state
          entity_id: climate.green_mountain_grill_gmg12272191
          state: heat
        - condition: template
          value_template: >-
            {{ state_attr('climate.green_mountain_grill_gmg12272191', 'temperature') | float(0) == 150 }}
      then:
        - action: climate.turn_off
          continue_on_error: true
          target:
            entity_id: climate.green_mountain_grill_gmg12272191
        - alias: "Check that the grill turned off"
          wait_template: "{{ is_state('climate.green_mountain_grill_gmg12272191', 'off') }}"
          timeout: "00:01:30"
          continue_on_timeout: true
        - if:
            - condition: template
              value_template: "{{ wait.completed }}"
          then:
            - action: logbook.log
              data:
                name: GMG smoker
                entity_id: climate.green_mountain_grill_gmg12272191
                message: "held 45 minutes with no change; turned off (fan cooldown)"
            - action: notify.mobile_app_chris_iphone
              data:
                title: "Grill shut down after the hold"
                message: >-
                  45 minutes at 150°F with no change, so the grill has been turned
                  off. Its fan runs for about 16 minutes to burn out the firepot.
                data:
                  push:
                    interruption-level: time-sensitive
                    sound:
                      name: default
                  tag: gmg_hold
          else:
            - action: climate.turn_off
              continue_on_error: true
              target:
                entity_id: climate.green_mountain_grill_gmg12272191
            - action: logbook.log
              data:
                name: GMG smoker
                entity_id: climate.green_mountain_grill_gmg12272191
                message: "held 45 minutes; the grill didn't confirm turning off"
            - action: notify.mobile_app_chris_iphone
              data:
                title: "Grill didn't confirm the shutdown"
                message: >-
                  The hold is over and the grill has been told to turn off twice,
                  but it still reads
                  {{ states('climate.green_mountain_grill_gmg12272191') }}.
                  Turn it off at the grill.
                data:
                  push:
                    interruption-level: time-sensitive
                    sound:
                      name: default
                  tag: gmg_hold
      else:
        - if:
            - condition: state
              entity_id: climate.green_mountain_grill_gmg12272191
              state: "off"
          then:
            - action: logbook.log
              data:
                name: GMG smoker
                entity_id: climate.green_mountain_grill_gmg12272191
                message: "the grill was turned off during the hold"
          else:
            - action: logbook.log
              data:
                name: GMG smoker
                entity_id: climate.green_mountain_grill_gmg12272191
                message: "the hold ended with the grill changed or unreadable; left as it is"
            - action: notify.mobile_app_chris_iphone
              data:
                title: "Grill left on after the hold"
                message: >-
                  45 minutes after probe 1 finished, the grill
                  {%- if states('climate.green_mountain_grill_gmg12272191') in ['unavailable', 'unknown'] %}
                  couldn't be read,
                  {%- else %}
                  is {{ {'heat': 'still heating', 'fan_only': 'in cold smoke'}.get(states('climate.green_mountain_grill_gmg12272191'), states('climate.green_mountain_grill_gmg12272191')) }},
                  set to {{ state_attr('climate.green_mountain_grill_gmg12272191', 'temperature') }}°F,
                  {%- endif %}
                  so it was left as it is. Turn it off yourself when you're done.
                data:
                  push:
                    interruption-level: time-sensitive
                    sound:
                      name: default
                  tag: gmg_hold
            - alias: "One hold per cook: wait for the grill to be turned off"
              wait_template: "{{ is_state('climate.green_mountain_grill_gmg12272191', 'off') }}"
              timeout: "12:00:00"

# 3. FLAMEOUT
- id: gmg_flameout
  alias: "GMG: Flameout - shut down"
  description: >-
    For a full minute the grill has reported no fire and been below 130°F,
    while it is set to heat. Turn it off so the auger stops feeding pellets
    into a dead firepot.
  mode: single
  max_exceeded: silent
  triggers:
    - trigger: template
      value_template: >-
        {{ is_state('binary_sensor.patio_gmg_smoker_fire_active', 'off')
           and state_attr('climate.green_mountain_grill_gmg12272191', 'current_temperature') | float(999) < 130 }}
      for: "00:01:00"
  conditions:
    - condition: state
      entity_id: climate.green_mountain_grill_gmg12272191
      state: heat
  actions:
    - action: climate.turn_off
      continue_on_error: true
      target:
        entity_id: climate.green_mountain_grill_gmg12272191
    - action: logbook.log
      data:
        name: GMG smoker
        entity_id: climate.green_mountain_grill_gmg12272191
        message: >-
          flameout at
          {{ state_attr('climate.green_mountain_grill_gmg12272191', 'current_temperature') }}°F;
          told to turn off
    - action: notify.mobile_app_chris_iphone
      data:
        title: "GMG ALARM: flameout"
        message: >-
          The fire is out while the grill was set to heat, and it has cooled to
          {{ state_attr('climate.green_mountain_grill_gmg12272191', 'current_temperature') }}°F.
          The grill has been told to turn off so it stops feeding pellets. Let
          it cool and clear the firepot before relighting.
        data:
          push:
            sound:
              name: default
              critical: 1
              volume: 1.0
          tag: gmg_flameout
    - alias: "Check that the grill turned off"
      wait_template: "{{ is_state('climate.green_mountain_grill_gmg12272191', 'off') }}"
      timeout: "00:01:30"
      continue_on_timeout: true
    - if:
        - condition: template
          value_template: "{{ not wait.completed }}"
      then:
        - action: climate.turn_off
          continue_on_error: true
          target:
            entity_id: climate.green_mountain_grill_gmg12272191
        - action: logbook.log
          data:
            name: GMG smoker
            entity_id: climate.green_mountain_grill_gmg12272191
            message: "flameout: the grill didn't confirm turning off"
        - action: notify.mobile_app_chris_iphone
          data:
            title: "GMG ALARM: flameout - grill still on"
            message: >-
              The grill has been told to turn off twice, but it still reads
              {{ states('climate.green_mountain_grill_gmg12272191') }}.
              Turn it off at the grill's controller.
            data:
              push:
                sound:
                  name: default
                  critical: 1
                  volume: 1.0
              tag: gmg_flameout

# 4. POSSIBLE GREASE FIRE
- id: gmg_grease_fire
  alias: "GMG: Possible grease fire - shut down"
  description: >-
    The grill was already above 400°F and jumped more than 40°F since the
    previous poll (at most 60 seconds earlier). GMG's manual says to turn the
    grill off, keep the lid closed and leave it plugged in.
  mode: single
  max_exceeded: silent
  triggers:
    - trigger: state
      entity_id: climate.green_mountain_grill_gmg12272191
      attribute: current_temperature
  conditions:
    - condition: template
      value_template: >-
        {% set old = trigger.from_state %}
        {% set new = trigger.to_state %}
        {% if old is none or new is none %}
          false
        {% else %}
          {% set before = old.attributes.get('current_temperature') | float(0) %}
          {% set after = new.attributes.get('current_temperature') | float(0) %}
          {% set seconds = (new.last_updated - old.last_reported).total_seconds() %}
          {{ before > 400 and after - before > 40 and seconds <= 60 }}
        {% endif %}
    - condition: state
      entity_id: climate.green_mountain_grill_gmg12272191
      state: heat
  actions:
    - action: climate.turn_off
      continue_on_error: true
      target:
        entity_id: climate.green_mountain_grill_gmg12272191
    - action: logbook.log
      data:
        name: GMG smoker
        entity_id: climate.green_mountain_grill_gmg12272191
        message: >-
          possible grease fire: {{ trigger.from_state.attributes.current_temperature }}°F to
          {{ trigger.to_state.attributes.current_temperature }}°F; told to turn off
    - action: notify.mobile_app_chris_iphone
      data:
        title: "CRITICAL: possible grease fire"
        message: >-
          CRITICAL ALERT: Potential grease fire detected! Smoker has been
          commanded OFF to initiate safe shutdown. DO NOT open the lid, DO NOT
          unplug the grill. Keep lid closed to starve oxygen. Call emergency
          services if uncontrolled.
        data:
          push:
            sound:
              name: default
              critical: 1
              volume: 1.0
          tag: gmg_grease_fire
    - alias: "Check that the grill turned off"
      wait_template: "{{ is_state('climate.green_mountain_grill_gmg12272191', 'off') }}"
      timeout: "00:01:30"
      continue_on_timeout: true
    - if:
        - condition: template
          value_template: "{{ not wait.completed }}"
      then:
        - action: climate.turn_off
          continue_on_error: true
          target:
            entity_id: climate.green_mountain_grill_gmg12272191
        - action: logbook.log
          data:
            name: GMG smoker
            entity_id: climate.green_mountain_grill_gmg12272191
            message: "possible grease fire: the grill didn't confirm turning off"
        - action: notify.mobile_app_chris_iphone
          data:
            title: "CRITICAL: grease fire - shutdown NOT confirmed"
            message: >-
              The grill has been told to turn off twice, but it still reads
              {{ states('climate.green_mountain_grill_gmg12272191') }}.
              Turn it off at the grill's controller. Keep the lid closed and
              don't unplug the grill.
            data:
              push:
                sound:
                  name: default
                  critical: 1
                  volume: 1.0
              tag: gmg_grease_fire

# 5. FIRE NOT LIGHTING
- id: gmg_fire_not_lighting
  alias: "GMG: Fire not lighting"
  description: >-
    The grill has been trying to light for 30 minutes and is still below
    130°F: an ignition that failed at startup, or a relight after a flameout
    that isn't taking. It only alerts; the grill keeps trying.
  mode: single
  triggers:
    - trigger: template
      value_template: >-
        {{ is_state_attr('climate.green_mountain_grill_gmg12272191', 'hvac_action', 'preheating')
           and state_attr('climate.green_mountain_grill_gmg12272191', 'current_temperature') | float(999) < 130 }}
      for: "00:30:00"
  actions:
    - action: logbook.log
      data:
        name: GMG smoker
        entity_id: climate.green_mountain_grill_gmg12272191
        message: >-
          still trying to light after 30 minutes, at
          {{ state_attr('climate.green_mountain_grill_gmg12272191', 'current_temperature') }}°F
    - action: notify.mobile_app_chris_iphone
      data:
        title: "GMG ALARM: the fire isn't lighting"
        message: >-
          The grill has been trying to light for 30 minutes and is only at
          {{ state_attr('climate.green_mountain_grill_gmg12272191', 'current_temperature') }}°F.
          Check the fire. If it's out, turn the grill off and let it cool,
          and clear the firepot before relighting.
        data:
          push:
            sound:
              name: default
              critical: 1
              volume: 1.0
          tag: gmg_fire_not_lighting
```

## What these can and cannot do

- **Home Assistant reads the grill every 30 seconds, over Wi-Fi that sometimes drops a reply.** These automations are a backstop, not a safety system. Stay within reach of a lit grill.
- **A shutdown is a single command, so it's checked.** The grill doesn't answer the turn-off command, so each automation waits up to 90 seconds for the grill to read as off. If it doesn't, the automation sends the command once more and tells you to turn the grill off at its controller.
- **Turning the grill off does not cut its air.** GMG's power-off starts a fan cooldown of about 16 minutes. This integration shows it as `Cooldown Fan`, and as the grill's `fan` action. Turning the grill off is still what GMG's manual says to do in a grease fire:
  - keep the lid closed until the fire is out;
  - don't unplug the grill;
  - call the fire department if the fire isn't going out;
  - never use water.
- **The grease-fire check compares two consecutive polls, and only while the grill is set to heat.** It misses:
  - a spike spread across two polls, with neither step above 40°F;
  - a flare-up during the cooldown after power-off.

  Before 3.2.0, a reply missing its first bytes could fake a sudden jump. Such replies are no longer read.
- **The flameout check may never fire.**
  - In 11,569 replies from five cooks, a grill that was on always reported its fire as starting up or running. When a cook fell to 150°F or below, the grill went back to starting up, and Fire Active counts that as burning.
  - A fire that dies mid-cook most likely shows as the grill trying to relight. This automation acts only if the grill then reports no fire while still on, which has never been seen.
  - What the grill reports when it gives up (display code `FAL`) is unknown. If it reports itself as off, this automation stays quiet.
  - The fire-not-lighting alert watches for a relight that isn't taking.
- **The fire-not-lighting alert only alerts.** The grill keeps trying to light until you step in.
  - **Why 30 minutes:** the four cold starts in the log reached running in 11 to 20 minutes. If your grill takes longer to light on a cold day, raise the 30 minutes.
  - **Why below 130°F:** one mid-cook return to startup in the log lasted 72 minutes, at 147-150°F. The limit keeps a long recovery like that from counting.
  - **A failed poll starts the 30 minutes again**, so the alert can come later than that.
  - **After a restart:** if Home Assistant starts while the grill is already trying to light below 130°F, this alert stays quiet for that attempt.
- **The hold runs once per cook.** If someone takes over, or the grill doesn't take the 150°F setpoint, the automation keeps running until the grill is turned off, for up to 12 hours. A failed poll or a replugged probe therefore can't start a second hold, unless Home Assistant has restarted in between (see the next point).
  - To hold again sooner, turn the automation off and on (which ends that wait), then run it.
  - If the grill can't be read at the end of the hold, the automation waits up to 10 minutes for it before leaving it on and telling you.
- **Don't restart Home Assistant while the grill is cooking.** A restart cancels whatever an automation is waiting for, and the hold forgets that it has run.
  - If probe 1 still reads at or above its target, the next failed poll starts the hold again. It sets the grill to 150°F, even if you had taken over, and turns it off 45 minutes later unless you change the setpoint. Failed polls happen often, so expect this within an hour or two of the restart.
  - That includes a restart during the 45-minute hold: the hold starts over. If probe 1 has cooled below its target by then, nothing turns the grill off, and it stays at 150°F until you do.
  - After a restart during a shutdown check, there's no retry.
- **No stall alert for a finished probe.** At or above its target, probe 1 reads flat for as long as the grill keeps it warm, so the stall monitor stays quiet there. Raise the target and it can alert again. If you keep a record of the target already announced (`sensor.grill_probe_1_announced_target`, with `sensor.grill_cook_started`), it stays quiet for that target too, after the probe has cooled below it.
- **The stall alert comes at most once every 4 hours.** The rate helper drops out whenever a poll fails, and without the limit each dropout during a stall would bring another alert.
- **The grill cannot report what its auger, fan or igniter are doing.** Its status reply has no bits for them, so none of these automations can use them.
- **Probe 1 Estimated Finish Time** projects the last 20 minutes of probe 1 readings to its target. It is:
  - `unknown` with fewer than 5 minutes of readings, during a stall or a drop, when the rise is too slow to measure in whole degrees (under about 4.5°F an hour), once the target is reached, and when reaching it would take more than a day;
  - `unavailable` when the grill is off or cooling down, the probe is unplugged, or no target is set.

  So it has nothing to add to the stall and hold notifications above. To show it somewhere else, such as a dashboard card or a regular update, give it a fallback: `| as_datetime | as_local` fails when the sensor is `unknown`. For example:

  ```jinja
  {% set finish = states('sensor.patio_gmg_smoker_probe_1_estimated_finish_time') | as_datetime(none) %}
  {{ 'done around ' ~ (finish | as_timestamp | timestamp_custom('%H:%M')) if finish else 'no finish time yet' }}
  ```
