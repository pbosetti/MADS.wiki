## Basic setup

You are going to need to prepare the broker desktop with the following windows:

* two terminals: one on the local computer, one with an ssh session to the Raspberry Pi. Place them both on the left half side of the screen
* The window of the MADSMetadata app: launch it from your home folder and place it on the top left quarter of the screen. The "enable logging" switch should be off, since the `mads-logger` service by default is not logging
* The MQTTExplorer: launch it, connect to the local broker and place it to the bottom left quarter of the screen

On a different desktop (CRTL+ALT+right arrow) you can also open the MongoDB Compass window.


## Check for the services

You want to be sure that all the needed services are working. You can check each service's state with `sudo systemctl status mads-<service>`. In particular:

* `mads-broker`: Click on connect in the MADSMetadata app: it it connects, then the broker is active.
* Start `mads feedback` and check if data are flowing from the Raspberry. If not, go to the Raspberry terminal and `sudo systemctl status mads-serial_reader`. Restart or start it if necessary.
* `mads-mqtt`: force start the acquisition on the Edge device. Mqtt messages are less frequent of the serial port ones, so you probably won't see them coming on the `mads feedback`: so temporarily stop the `serial_reader.service` on the Raspberry and check again. Also, ensure that the MQTTExplorer is updating with the incoming messages (this is to check the MQTT part of the transmission).

**Remember** that if a service seems having problems, it is better to stop it and launch the agent manually, so you can inspect the output (e.g. `mads source matt.plugin`).


## Prepare the logs

In the MADSMetadata app, fill in the details. It is suggested that you prepare a JSON description in a separate file, then copy-paste it in the comment section (checking the JSON flag). This way, the comment field would be more easy to query. Keep that file for later changes, so you will have the same info structure in all of your tests.

If everithing is OK and data are showing in the `mads feedback`, then you can toggle the "enable logging" switch and start collecting data. Just before running the machining operation **do not forget** to click on the "mark with info" button, then on the "mark in" button, to mark the beginning of the test. When the machining is completed, click on "mark out" and then toggle the "enable logging" switch.


## Change settings

If you need to change the settings, note that the `mads-broker.service` reads the settings from the file located at `../etc/mads.ini`, which under normal installation is `/usr/local/etc/mads.ini`. That is the file that you need to edit (with `code /usr/local/etc/mads.ini`)

Also, remember that for the new settings to be loaded the broker itself must be restarted (`sudo systemctl restart mads-broker`) and also all agents need to be restarted (or at least those that had a configuration change). You can request a restart of all agents (on any device connected to the broker) with the MADSMetadata GUI (button "Restart").


## Checklist

* Ensure all agents are working 
* Start MQTT data streaming on Siemens Edge device (if not automatic)
* Ensure information are flowing through `mads feedback`
* Complete the MADSMetadata info
* Enable logging
* "Mark with info"
* "Mark in"
* ...*perform the test*...
* "Mark out"
* Disable logging
* Stop MQTT data streaming on Siemens Edge device (if not automatic)

## Copying the database

Before copying the database you **need to stop the MongoDB server**, then you can zip the whole `db` folder:

```sh
docker stop mads-mongo
cd /data
sudo tar czf mfja_mads_db.tgz db
docker start mads-mongo
```

The `mfja_mads_db.tgz` is there ready to be copied elsewhere.



