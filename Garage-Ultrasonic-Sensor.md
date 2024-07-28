Ultrasonic sensors to detect if a car is in the garage stall by measuring the distance from the sensor to the floor. Sensor mounted on the bottom of the garage opener motor housing pointing down to the floor (esp32 tucked into light housing).  If the distance is greater than X, then a car is in the garage. If so, one can show the image of the car or not show it if it isn't in the garage on a picture-elements card / floor plan.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/b2a4df6c-aa06-46d0-8261-6f71d8e9a4f3">


# Hardware
* Ultrasonic Module HC-SR04 Sensor
* ESP-WROOM-32 ESP32 ESP-32S Development Board
<img width="400" alt="image" src="https://github.com/user-attachments/assets/b8b4e720-d3a5-4eed-bb2e-aa4a11359fb8">


# Main Code
[Full code available on GitHub](https://github.com/smurf12345/home-assistant/blob/main/garage-ultrasonic-sensor.yaml)
# Subset of Main Code

* Setup sensor based on the GPIO pins used.  In this code, I'm using 1 ESP32 and 2 sensors to detect 2 cars.
* Set <code>timeout</code> to based on the distance to the floor to avoid odd readings.  
* Tune it using <code>filters</code> to avoid excessive reporting as distance readings flucuates at the decimal level.
* Configured template binary_sensors to output true/false if car is in stall into an Home-Assistant entity.  

```
sensor:
  - platform: ultrasonic
    trigger_pin: GPIO22
    echo_pin: GPIO23
    name: "Right Garage Ultrasonic"
    id: Right_Garage_Ultrasonic
    update_interval: 15s
    pulse_time: 20us
    timeout: 3.5m
    filters:
      - delta: 0.03
  - platform: ultrasonic
    trigger_pin: GPIO18
    echo_pin: GPIO19
    name: "Middle Garage Ultrasonic"
    id: Middle_Garage_Ultrasonic
    update_interval: 15s
    pulse_time: 20us
    timeout: 3.5m
    filters:
      - delta: 0.03

binary_sensor:
  - platform: template
    name: Right Garage Occupancy
    lambda: |-
      if (id(Right_Garage_Ultrasonic).state < 2.0) {
        // car is home.
        return true;
      } else {
        // car is not home.
        return false;
      }
  - platform: template
    name: Middle Garage Occupancy
    lambda: |-
      if (id(Middle_Garage_Ultrasonic).state < 2.0) {
        // car is home.
        return true;
      } else {
        // car is not home.
        return false;
      }
```

# Picture-Entity YAML
Example YAML to conditionally display picture of car in garage depending on status returned from the ultrasonic sensor. Additionally, display the distance measured from sensor.  Images used for the cars us the full canvas of the floorplan with a transparent background.  This helps prevents resizing and positioning of the images. Same goes with using the transparent 1x1 pixel image when car is not detected.
```
elements:
  - conditions:
      - entity: binary_sensor.middle_garage_occupancy
        state: 'on'
    elements:
      - entity: sensor.ev_charger_1_status
        tap_action: none
        hold_action: none
        double_tap_action: none
        style:
          left: 0%
          top: 0%
          width: 100%
          transform: none
        filter: brightness(100%)
        state_image:
          Charging: https://ha.planetmurphy.com/local/images/Car_Pachy2.png
        state_filter:
          Charging: drop-shadow(0px 0px 10px teal)
        image: https://ha.planetmurphy.com/local/images/Car_Pachy2.png
        type: image
    type: conditional
  - entity: binary_sensor.right_garage_occupancy
    style:
      left: 0%
      top: 0%
      width: 100%
      transform: none
    state_image:
      'on': https://ha.planetmurphy.com/local/images/Car_Jeep2.png
    tap_action: none
    hold_action: none
    double_tap_action: none
    image: https://ha.planetmurphy.com/local/images/transparent_1x1.png
    type: image
  - entity: sensor.middle_garage_ultrasonic
    style:
      font-size: 75%
      left: 31%
      top: 66%
      color: RGBA(175,175,175,1)
    type: state-label
  - entity: sensor.right_garage_ultrasonic
    style:
      font-size: 75%
      left: 46%
      top: 69%
      color: RGBA(175,175,175,1)
    type: state-label
image: /local/images/floorplan.jpg
type: picture-elements
```