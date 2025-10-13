# Preparations

> :information_source: Error-free use of the productive environment is currently only possible with the BPA-Lab computer

1. 
a) First, the power strip for the TP-Link (WLAN router) and Raspberry Pi (MQTT broker) must be switched on 
b) Second, the power strip for the factory need to be switched on

2. Then the power cable for the warehouse robot must be connected and the warehouse robot must be switched on via the TXT-controller

3. After a short time, check on both the TXT-controller of the warehouse robot and the factory whether they have automatically connected to the local network of the BPA-Lab. 

> For the **TXT controller of the warehouse robot**, use the **touchscreen** to go to **Settings**, then to **Network** and then to **WLAN-Setup**. The IP-address **10.0.0.12** should be displayed there if the warehouse robot is connected correctly. 

> For the **TXT controller of the factory**, use the **touchscreen** to go to **Settings** and then **Network**. There should be the item **Wi-Fi** with the display **Connected to BPALabLocal**. If this is the case, the factory is correctly connected to the local network

4. Now the program **ThKBpaLabFactory.py** must be loaded on the TXT-controller of the factory and then started.
 
> Use the **touchscreen** of the TXT-controller of the factory and go to **File**. You need to click on the folder **ThKBpaLabFactory** and then on the file **ThKBpaLabFactory.py**. Afterwards you should be able to click **Load**. Now you can just start the program via the red power button on the touchscreen showing **ThKBpaLabFactory**.

> :information_source: It is important that the program runs continuously during execution and is not switched on and off (if it has to be stopped and restarted anyway: follow the instructions in [Factory does not send MQTT messages](https://github.com/BpaLabTHCologne/bpa_lab_demonstration_factory/wiki/Use-of-the-productive-environment-of-the-model-factory/_edit#factory-does-not-send-mqtt-messages))

5a. Next, the BPA-Lab computer must be **connected to the local BPA-Lab network via WLAN** and must be given **Internet access via a LAN connection**. The The LAN connection box **S.17.1.A07** must be used.

> :information_source: The LAN connection must be activated individually for each computer. Therefore, **the LAN connection can only work with the BPA Lab computer at the moment**

5b. In case another computer shall be used, two WLAN adapter are required. One shall be connected to the local BPA-Lab network and the other one to WLAN with internet acess. 


After these preparations, you can continue with step 5 of README.md

# Known errors during execution and their solution

## Factory does not send MQTT messages

There may be a problem in the MQTT communication between the “FactoryMainBPALabThKoeln.py” running on the TXT controller of the factory and the Docker container “bpa_lab_manufacturing_process”.

This error can occur if, for example, the program “FactoryMainBPALabThKoeln.py” stops and is restarted on the TXT controller of the factory. This breaks the connection between the mentioned program and the docker container “bpa_lab_manufacturing_process”. 

**To fix the problem, the docker container “bpa_lab_manufacturing_process” must also be restarted after restarting the program.**
