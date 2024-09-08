# Home-Assistant In-Wall Touchscreen Dashboard

<img width="600" alt="image" src="https://github.com/user-attachments/assets/d782f108-0ca8-4751-bc8d-bd8eac932f9c">

## Hardware
* Elo Touch 2703LM (E125114) 27" 1080p Full Touchscreen LED LCD Monitor
* Beelink Mini S12 Pro Mini PC

## Integrations
* Hass.Agent ([Hass.Agent](https://github.com/LAB02-Research/HASS.Agent-Integration)) - Allows Home-Assistant to control remote computer, send notifications, creates sensors for computer, etc.  Currently using it to put the monitor to sleep and wake the screen based motion detected in the Kitchen area.
* Wallpanel ([lovelace-wallpanel](https://github.com/j-a-n/lovelace-wallpanel)) - Screensaver/slideshow for when screen is not in use.  Great for displaying digital art.
* Lovelace Card Mod ([lovelace-card-mod](https://github.com/thomasloven/lovelace-card-mod)) - Allows for fine tuning CSS layout
* Week Planner Card ([week-planner-card](https://github.com/FamousWolf/week-planner-card)) - Calendar Events
* Browswer_mod ([hass-browser_mod](https://github.com/thomasloven/hass-browser_mod)) - Allow Home-Assistant to control remote browsers

## Mods
* Make toolbar at top transparent by adding to themes<br>
`   app-header-background-color: "transparent"`  
`   app-header-text-color: "white"`

## Windows 11
* Chrome Browser Full Screen At Startup
* Modify Chrome shortcut: "C:\Program Files\Google\Chrome\Application\chrome_proxy.exe" <ha url here> --start-fullscreen
* Copy short cut to Windows startup folder: "C:\Users\<user here>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup"
* For now, not using Windows kiosk mode / assigned as it is too locked down.

## Customizations
* Lovelace Card YAML Configurations can be found in Github code section ([Lovelace Cards](https://github.com/smurf12345/home-assistant))


