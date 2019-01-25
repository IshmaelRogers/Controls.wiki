## **Closed-loop Controls**

![](https://github.com/IshmaelRogers/Controls/raw/master/images/blockdiagram.jpg)

A closed-loop control features a sensor that constantly monitors the output of the system. The output of the system is compared to the desired input of the system and an error signal is generated through the summing node. A well-designed and finely tuned feedback controller is essential in applications where predictability is limited. Closed-loop controls can function in a wide range of operating conditions. 

* ![](https://camo.githubusercontent.com/fa138e9903b296b7619cb612dad4dbab856e5317/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f72287429) - Is the input signal or desired set point

* ![](https://camo.githubusercontent.com/7e0ff093b2fa2acd7e99e61499c79bfd1fa58b3f/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f79287429) - Is the output of the system

* ![](https://camo.githubusercontent.com/2f37747e601d56d772a0e40a940888a3dc458faf/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c73756d)- Is the summing node that calculates the difference between the desired set point and the output measured by the sensor.

* ![](https://camo.githubusercontent.com/65128421df6b56e8eb8e03e4a040271ff3929a6c/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f652874292673706163653b3d2673706163653b722874292673706163653b2d79287429) -The error signal feeds into the systems controller. NOTE: The controller takes this error signal and adjusts the system's parameters that will drive the error to zero.

* ![](https://camo.githubusercontent.com/f131a42312b0e269d40fa04cc3ce269a9529cb52/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f75287429) - The control signal represents the output of the controller and the input to the plant

### **Below is the block diagram of a simple cruise control system**
![](https://github.com/IshmaelRogers/Controls/raw/master/images/closed_loop.PNG)

### **PID**

The PID controller is known for being the most reliable control scheme in the industry. It is relatively inexpensive and easy to use. In some applications they are ideal because they do not require a mathematical model for the plant.

** NOTE: The hardware used for PID control is also known as an operational amplifier**

The primary purpose of the PID is to keep track of its input's (![](https://camo.githubusercontent.com/65128421df6b56e8eb8e03e4a040271ff3929a6c/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f652874292673706163653b3d2673706163653b722874292673706163653b2d79287429) ) past and present values. Equipped with this knowledge, it is able to predict future values.

If we isolate the controller portion of the block diagram and "look inside" we can understand how the control signal,  ![](https://camo.githubusercontent.com/f131a42312b0e269d40fa04cc3ce269a9529cb52/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f75287429) is produced.

### **Three components**

Proportional, Integral, Derivative components take the error, e(t) = r(t) -y(t) and manipulates it.

NOTE: The algebraic sum of these components represent the control signal.

There are three parameters associated with each component that needs to be tuned by the designer in order to achieve optimal performance and stability.

![](https://github.com/IshmaelRogers/Controls/blob/master/images/idealcontroller.PNG)
### **Controller Gains**
Constants that scale to each component

![](https://camo.githubusercontent.com/b693032812284445a3b15cbba6e5dbbe22c88699/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f6b5f7b707d) , 
![](https://camo.githubusercontent.com/805a413b2ece48631355a11468ab707f6c1baf11/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f6b5f7b697d) , 
![](https://camo.githubusercontent.com/bebcb0d355e0218f9fa92cba60db7406fbbd7228/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f6b5f7b647d)

Setting individual gains to zero allow for the possibility to create combinations of controllers that can meet specific needs for a system. For completeness, I present the explicit equation for the control signal:

![](https://camo.githubusercontent.com/c3b176289472559e991a1bdb2b04a14b8a8f3230/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f752874293d2673706163653b6b5f7b707d652874292b6b5f7b697d5c696e745f7b307d5e7b547d65285c74617529645c7461752673706163653b2b6b5f7b647d5c667261637b5c6d617468726d7b647d2673706163653b652874297d7b5c6d617468726d7b647d2673706163653b787d)

To gain a better understanding of the types of controller combinations available, we will discuss some common combinations below as they might be applied to a quadcopter.

![](https://github.com/IshmaelRogers/Controls/raw/master/images/quad.jpg)

### P-Control

Consider a fictional quadrotor that has one of the following sensors for measuring it's altitude:
* Barometer
* GPS
* Ultrasonic transducer

When the drone is powered on, the pre-programmed flight path commands the motors to ascend to 10 meters, hover for 8 seconds and move north east maintaining the same altitude.

At the very beginning of it's flight plan, the error in altitude is 
![](https://camo.githubusercontent.com/e0139d61b517b11db5c1e6c2a460c6a082eb0189/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f652874292673706163653b3d2673706163653b722673706163653b2d2673706163653b792874292673706163653b5c5c) 

![](https://camo.githubusercontent.com/4efe6cd2b47f4e8206ebd30b5fc40756aa1f33d3/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f3d2673706163653b31302673706163653b6d2673706163653b2d2673706163653b30) ![](https://camo.githubusercontent.com/d8e5f5ce6ff0375b194975ac28b843b46208ecec/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f3d2673706163653b31302673706163653b6d)

When the sensors on the drone detect the large error, it commands the motors to produce a vertical thrust that is directly proportional to the error.

![](https://camo.githubusercontent.com/fa638f319456146c9d7de9a106812fbc32d3869b/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f752874293d6b5f7b707d5c74696d65732673706163653b65287429)

NOTE: As the quadrotor approaches the desired altitude, the error decreases and thus the controller's input also decreases.

**Effects on k_p**

As k_p increases:
* there is an overshoot increase
* frequency of oscillations increases

As k_p decreases:
* proportional droop decreases 

![](https://github.com/IshmaelRogers/Controls/raw/master/images/kp_characteristics.png)

Many real-world systems are governed by second-order differential equations and exhibit a transient, oscillatory response to a step input before setting to some steady-state value.

![](https://github.com/IshmaelRogers/Controls/raw/master/images/stepResponse.png)

**Performance Parameters**

![](https://camo.githubusercontent.com/de1f59a7100a3d1f1fe839a1e7c1767233985e7b/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f545f7b527d) - the rise time is the time required to move from a specified low value to a specified high value. 

NOTE: Expressed as percentage of the final value i.e 0% to 100% of its final steady-state value.

![](https://camo.githubusercontent.com/914f83446ea128ffb771fd94868a840c4a1172af/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f545f7b707d) - the time required to reach the first overshoot peak

![](https://camo.githubusercontent.com/135751b57efc073bad3b10c2b34458d701e75f16/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f4d5f7b4f537d3d5c667261637b7928545f7b707d292d7928545f7b73737d297d7b7928545f7b73737d297d2673706163653b5c74696d65732673706163653b313030) - maximum percent overshoot

![](https://camo.githubusercontent.com/c7e49d3c8a790150a1f1812453e21297f612a671/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f545f7b737d) - the time required for the response to reach and stay within a range of the final steady-state value ( 2 to 5 % of ![](https://camo.githubusercontent.com/7d4caa45a56897bc26ca5b63dcbd9f973e6b6e86/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f795f7b73737d) )

**Damping**

A damper is any mechanism that dissipates energy usually associated with friction.

* Under damped systems oscillate with greater magnitude and frequency than more heavily damped systems
* Critically damped system have no oscillations
* Over damped systems (i.e., even more damped than critically damped) also do not oscillate and their time to reach a steady-state value increases.

![](https://github.com/IshmaelRogers/Controls/raw/master/images/typesofoscillations.png)

## PI-Control

When there are strict design requirements on the amount of steady-state error (SSE) that is tolerable, the P controller alone is not enough. In general the PI controller is necessary to eliminate or reduce the SSE. Adding the integral gain can smooth certain types of noise. Similar to that of proportional gain, it is not possible to make the integral gain randomly large with consequences.

Note: If ![](https://camo.githubusercontent.com/805a413b2ece48631355a11468ab707f6c1baf11/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f6b5f7b697d) is too large, the overcompensation of the error can cause the oscillations to increase in magnitude i.e increased instability.

We increase the control input in relation to the total accumulated error. Simply put, the integral controller takes into consideration all the past system error values. Thus, even small errors will eventually be amplified and cause the controller to increase its input to the plant.

![](https://github.com/IshmaelRogers/Controls/raw/master/images/PV&SP.png)

PV = Process Variable (measured output) SP = Set Point (reference signal)

**Implementing the continuous time controller equation on a computer**

The graphs below compares how a computer interperts a mobile robot's varying speed as it accelerates to its desired destination. The image at the top is an example of how humans perceive the graph (continuously). The image at the bottom is an example of how computer perceive the graphs, (discretely). NOTE: The computer only "see" the samples at periodic intervals usually defined by a sampling rate. Therefore, discrete-time approximations are needed for both integral and derivatives.

![](https://github.com/IshmaelRogers/Controls/raw/master/images/contvsdisc.png)
