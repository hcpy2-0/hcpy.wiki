# Install
- open Add-ons in HomeAssistant Settings
- Go to "Add-On Store"
- add new repository:
<img width="1221" alt="image" src="https://github.com/hcpy2-0/hcpy/assets/58977600/716299e5-4855-4b61-8886-b1ab7f3a481b">

- add `https://github.com/hcpy2-0/hcpy`
<img width="386" alt="image" src="https://github.com/hcpy2-0/hcpy/assets/58977600/13c601d4-aff6-4784-9968-e5eb0e81fd45">

- reload the page. The Addon should appear.
- Click on Addon and install.

# Configure
- copy your `devices.json` (generated with hc-login.py) to the `share` folder located in homeassistant base dir. 
- open the `devices.json` file and check the value of the `host` key. if the host is not a full qualified domain name, add your local domain. eg.: `"host": "SIEMENS-Dishwasher",` change to `"host": "SIEMENS-Dishwasher.fritz.box",` or use the IP address of the device (but then make sure that the device has a static ip).

<img width="966" alt="image" src="https://github.com/hcpy2-0/hcpy/assets/58977600/9b79c287-ec89-4c25-be82-337ba6b1adfc">

- now go to the addon configuration page and fill out like in the image above.
- In case you use the mosquitto mqtt addon, simply create an user in homeassistant. Sometimes a reload of the addon is necessary. Then you can use this user for the mqtt auth.