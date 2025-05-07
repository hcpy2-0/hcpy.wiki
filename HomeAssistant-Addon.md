# Install

- Use the following link to add the repository or follow the additional instructions:

[![Add this add-on repository to your Home Assistant instance.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub%2Ecom%2Fhcpy2%2D0%2Fhcpy%2F)

- open Add-ons in HomeAssistant Settings
- Go to "Add-On Store"
- add new repository:
<img width="1221" alt="image" src="https://github.com/hcpy2-0/hcpy/assets/58977600/716299e5-4855-4b61-8886-b1ab7f3a481b">

- add `https://github.com/hcpy2-0/hcpy`
<img width="386" alt="image" src="https://github.com/hcpy2-0/hcpy/assets/58977600/13c601d4-aff6-4784-9968-e5eb0e81fd45">

- reload the page. The Addon should appear.
- Click on Addon and install.
- Start the addon (this creates the relevant config folder for later steps, we don't expect it to run properly yet)

# Configure from Advanced SSH & Web Terminal Addon (Preferred)

- Add a user to the SSH addon via the configuration menu
- Turn off `Protection Mode` and restart the SSH addon
- Type `docker images` to show installed addon images, take a note of the hcpy `IMAGE ID` value:

![image](https://github.com/user-attachments/assets/d719981b-c3f1-4b95-845b-802179ca692d)

- Type `ls /addon_configs`, take a note of your hcpy configuration directory unique identifier (if this folder doesn't exist ensure you have started the HCPY addon). This short path will not be used, ensure you use the full `/mnt/data/supervisor/addon_configs` path in the next step:

![image](https://github.com/user-attachments/assets/7f872b9c-5f4a-4c79-b33c-2cb716777ad2)

- Run the following command (replacing the `FOLDERID` and `IMAGE_ID` identifiers with those obtained above) to retrieve the devices.json file  by copy and pasting the generated URL into a browser and observing the relevant `code` and `state` values from the network tab.

![image](https://github.com/user-attachments/assets/14626682-3705-4aee-9d83-f7cce817b152)

```
docker run -ti -v /mnt/data/supervisor/addon_configs/FOLDERID_hcpy:/config IMAGE_ID /app/hc-login.py /config/devices.json
```

- See the later section on Obtaining Code and State for advice on completing the OAUTH challenge/response if required.

# Configure from HAOS command line

- Make sure you are able to copy and paste from the Hypervisor console or later steps will be difficult to retype
- Access the command line of your HAOS either via SSH or Hypervisor:
![image](https://github.com/user-attachments/assets/f659b57a-99a8-407b-8c77-5e862b64593c)
-  Type `login` to get a shell via the prompt
- Type `docker images` to show installed addon images and take a note of the `IMAGE ID` value:

![image](https://github.com/user-attachments/assets/53652c0a-1d53-47b3-b992-f23b4b4177e3)
- Type `ls /mnt/data/supervisor/addon_configs/` and take a note of your hcpy configuration directory
- Run the following command (replacing the `FOLDERID` and `IMAGE_ID` identifiers with those obtained above) to retrieve the devices.json file  by copy and pasting the generated URL into a browser and observing the relevant `code` and `state` values from the network tab.
![image](https://github.com/user-attachments/assets/eb68dd96-aa41-4db7-89e4-1fbe2db8504f)

```
docker run -ti -v /mnt/data/supervisor/addon_configs/FOLDERID_hcpy:/config IMAGE_ID /app/hc-login.py /config/devices.json
```

# Obtaining authentication `code` and `state`:

**The challenge response in this step is time-sensitive. Recommend that it is performed  within 60s to prevent issues, as we haven't determined the expiry period.**

- Generate the api-home-connect.com OAUTH URL using the hc-login.py script as detailed above (this can also be performed on a local Python install and the `devices.json` file can be copied to the HA host.
- Access the URL in the browser (Chrome is recommended):
![image](https://github.com/user-attachments/assets/c4385d3d-2664-4683-b61e-9ed083fa386d)
- Press F12 to access developer tools and view the network panel:
- Login to the first HomeConnect page and you will be redirected to a SingleKeyID login:
![image](https://github.com/user-attachments/assets/ece532e4-0ddd-4800-9b8c-2215f96d92ed)
- View the `prod` redirect to `hcauth` (filter by `Doc` in the network filter can help):
![image](https://github.com/user-attachments/assets/fde971b0-186f-418d-bb2c-653586784e97)
- Copy and paste the `code` and `state` values (between `=` and `&`) into the the `Input code:` and `Input state::` prompts to generate devices.json
![image](https://github.com/user-attachments/assets/bebdf80f-d8c0-444c-adac-3ee2e29e24d9)
- The `code` value will normally end with a `%3D` value, there is no need to URL decode this value

# Final configuration
- Open the `devices.json` file and check the value of the `host` key. if the host is not a full qualified domain name, add your local domain. eg.: `"host": "SIEMENS-Dishwasher",` change to `"host": "SIEMENS-Dishwasher.fritz.box",` or use the IP address of the device (but then make sure that the device has a static ip).

![image](https://github.com/user-attachments/assets/679a8915-dd46-4f0c-a42f-98bffee7b1d9)

- now go to the addon configuration page and fill out like in the image above.
- In case you use the mosquitto mqtt addon, simply create an user in homeassistant. Sometimes a reload of the addon is necessary. Then you can use this user for the mqtt auth.
- Restart HCPY addon and check the logs to ensure it is working as intended