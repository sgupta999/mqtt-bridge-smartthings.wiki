# Install
To install the module, just use npm:

`$ npm install -g mqtt-bridge-smartthings`

If you want to run it, you can simply call the binary which is in the **bin** folder
```
$ smartthings-mqtt-bridge
Starting SmartThings MQTT Bridge - v1.0.1
Loading configuration
No previous configuration found, creating one
```

# Configure

1. Customize the MQTT host (config.yml) and devices (devices.yml)

    ```
    $ vi config.yml
    $ vi devices.yml
    # Restart the service to get the latest changes
    ```
    (you can use any editor, but vi is used as an example here)

2. Take note of the IP address and the mac address of the network port on this device. 

# Create the smartthings devices and smartapp

1. Install the [MBS-Bridge Device Handler] in the <smartthings IDE> by selecting <My Device Handlers> 
   Add a new device handler by using the "Create via code" option. Copy and paste in the code.

2. Add the "MQTT Bridge" device in the <smartthings IDE> by selecting <My Devices>.
   Create a new device, and call it MQTT Bridge (or something memorable!) for the name. 
   Select "MBS Bridge" for the type. 

3. Configure the "MQTT Bridge" device either in the smartthings IDE or in the mobile application.
   Enter the IP Address, Port, and MAC Address of the machine running the mbs-server process, service or docker container.

4. Install the **MBS SmartApp Lite** or **MBS SmartApp Full** on the <smartthings IDE> by selecting <My SmartApps>. 
   Create a new SmartApp by using the "Create via code" option. Copy and paste in the code.

6. If using a Tasmota device install the [**Tasmota SwitchSensor**] or any other Tamota device from the Tasmota Device Type folder.

7. Install the [Tasmota SwitchSensor] or any other Tamota device from the Tasmota Device Type folder, in the <smartthing IDE> by selecting <My Device Handlers> 
   Add a new device handler by using the "Create via code" option. Copy and paste in the code.

8. Add the "tasmota" device in the <smartthings IDE> by selecting <My Devices>.
   Create a new device, and call it a friendly name. 
   Select the appropriate tasmota device handler, as created above, for the type. 

9. Configure the Smartthings MQTT Bridge SmartApp, from your mobile device.
   Select the devices you want to subscribe to.
   Select the bridge device (MQTT Bridge) that you just installed.

10. From your mobile device, select your MQTT device from <Things>.
   Check <recently> to confirm if the device is populated with events.

11. If ST is receiving messages from the bridge but the bridge is not receiving any messages from ST then most liley IP Address, Port, and MAC Address configuration is not correct

12. If neccessary go back to the **device.yml** and edit (or create) the devices and ensure the name of the device matches the friendly name given to the smartthings device created above.