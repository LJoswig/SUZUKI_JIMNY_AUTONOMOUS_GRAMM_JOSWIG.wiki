#  Operation Guide: Jetson & RC Jimny

This wiki page covers Jetson setup, SSH access, ROS 2 startup, and RC control of the Jimny.

***
## 1. Jeston Hardware Connections
<!-- Insert photo of the Jetson with all cables connected. -->
<!--Insert photo of car battery cable for boards/drivers -->
<!--Insert photo of Jetson with DCDC converter and battery)-->
Before powering on the system, check that all wiring is securely connected (see [Wiring Diagram](LINK)).
1. **Car battery:** Connect the cable from the vehicle’s 12 V battery to the supply cable for the boards and motor drivers.
2. **HDMI dummy plug:** Connect it **before powering on the Jetson**. It simulates a connected monitor and is used for headless operation in the current setup.
3. **Lithium-ion battery:** Plug the power supply cable into the Jetson. A DC–DC converter is connected between the battery and the Jetson. ⚠️ **Warning:** Check the voltage of the 6S Li-ion battery (10,500 mAh) with a multimeter before use. It should be above 24 V for an estimated runtime of 2–3 hours. Recharge the battery if its voltage drops below 21 V.
4. **Cube Orange:** Plug the Cube Orange USB cable into the vertical slot of the Jetson.
5. **Steering Board and SteerfBoard:** Plug the two USB cables into the horizontal USB ports (one top and one bottom). The physical order does not matter: identify each board’s serial device path in the terminal.