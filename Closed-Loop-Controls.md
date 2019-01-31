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

The graphs below compares how a computer interprets a mobile robot's varying speed as it accelerates to its desired destination. The image at the top is an example of how humans perceive the graph (continuously). The image at the bottom is an example of how computer perceive the graphs, (discretely). NOTE: The computer only "see" the samples at periodic intervals usually defined by a sampling rate. Therefore, discrete-time approximations are needed for both integral and derivatives.

![](https://github.com/IshmaelRogers/Controls/raw/master/images/contvsdisc.png)

**The Integral** 

In calculus the integral represents the area under a curve. In discrete-time scenarios, this can be approximated as simply summing rectangles.

![](https://camo.githubusercontent.com/2cc304b46f238669f16376ee5b8872c6b7dd8f20/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c696e745f7b307d5e7b747d65285c74617529645c7461752673706163653b5c617070726f782673706163653b5c73756d5f7b6b3d317d5e7b6e7d655f7b6b7d5c44656c74612673706163653b74)

* ![](https://camo.githubusercontent.com/b844ee57b4508c025f706b04b3d6ef4fc42cf4e4/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f655f7b6b7d) - the error at each point (i.e the height of the rectangle)

* ![](https://camo.githubusercontent.com/92226c4609ac0352f3113bf1cd200e5bbf46bf12/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c44656c74612673706163653b74) - the time interval (i.e the width of the rectangle)

![](https://github.com/IshmaelRogers/Controls/raw/master/images/rectangles.png)

**NOTE**: At each new time-step, the computer program should compute the new error and add it to the accumulated sum.

![](https://camo.githubusercontent.com/90608eaaa63aa43f5a60056ba0904a8c822df9f9/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f455f7b6b7d3d2673706163653b455f7b6b2d317d2673706163653b2b2673706163653b655f6b)

**Effects of k_i**

As Ki increases:

* Rise time: Decrease
* Overshoot: Increase
* Settling Time: Increase
* Steady-state error: ecrease
* Stability: Degrade

Adding the integral gain allowed us to minimize the SSE but increase the settling time and percent overshoot.

## PD-Control

The derivative term attempts to predict what the error will be by linearly extrapolating the change in error value. When the system takes into an account the rate of change in error, it can approach the setpoint much more elegantly and rapidly.

**NOTE**: All this means that it looks to future values. NOTE: The finite difference approximation of the derivative is the slope of the tangent line

**Single-step backwards difference formula**

The derivative of a function is the slope of the tangent line evaluated at a particular point. We can approximate the slow with the following formula:

![](https://camo.githubusercontent.com/1ed01d77f57abb9eff2433cf3da92c321b580f09/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f7b667d2728785f7b6b7d295c617070726f782673706163653b5c667261637b6628785f7b6b7d292d6628785f7b6b2d317d297d7b5c44656c74612673706163653b747d5c52696768746172726f772673706163653b5c667261637b655f7b6b7d2d655f7b6b2d317d7d7b5c44656c74612673706163653b747d)

**Effects on k_d**
As kd increases, overshoot decreases.

## PID Control

There are some applications in which PID is not the best choice controller.

**Limits**

0. Reactive to disturbances - The controller must first detect an error before it can correct it.
1. Dead time - The delay from when a controller output signal is issued until the system begins to respond. 
2. Lag
3. Higer order dynamics
4. No mathematical model - Therefore there is no guarantee for stability
5. Not optimal - if performance is necessary, another controller type is nec

## Real life Case - Integrator Windup

The ideal version of the PID is not used much in industry.
**Time Constant Version**

The integral term can help eliminate steady-state error pretty well by make the control effort proportional to the accumulated error. This approach does not work particularly well when the system's setpoint changes by a significant amount and the system dynamics are slow.

**Integral Windup Examples**
If the temperature in a room is 50 degrees Fahrenheit and the set point was moved to 75 degree the heating system could take hours to drive the temperature to the desired set point. Until he tracking error is zero, the integral term would continue to grow. Slow dynamics and coupled with the accumulated error would cause the furnace to increase the temperature even though the setpoint has already been reached, thus causing a large overshoot. The system would then spend time trying to unwind the accumulated error before it reaches the desired set point.

**Actuator Saturation**
If the setpoint were changed far enough it may not be possible to ever reach the desired goal even if the actuators were operating at 100% output (saturated). At this point the only thing the operator could do is move the setpoint to an achievable level.

To correct integrator windup is to stop integrating the error id the controller output is fully saturated.

## Real life Case - Noise

High frequency noise - believes it sees a large change in error, response with large control effort. Low pass filter for high frequency noise degrades the performance of the PD controller because it relies on responding to the rate of change in the error.

A low pass filter [insert equation] has the following equation

alpha is a smoothing factor the smaller alpha is the more high frequency noise is suppressed

The 1st order recursive filter adds lag i.e delays the controller input to the system.

```python

import numpy as np
import matplotlib.pyplot as plt

f1 = 5 # Hertz
w1 = 2*np.pi*f1 # angular frequency
f2 = 50 # Hertz
w2 = 2*np.pi*f2 # angular frequency

# Create an array of time points
N = 500
t = np.linspace(0,5,N)

# Create signals
pure = np.sin(w1*t) # pure sine wave
noise = np.sin(w2*t) + np.random.normal(0, 0.2, N) # Normally distributed random noise
 # 0   = mean of the normal distribution
 # 0.2 = standard deviation of the normal distribution
 # N   = number of elements in the array
signal = pure + noise # noisy sine wave

# Recursive low-pass filter
alpha = 0.2 # alpha closer to zero means stronger smoothing effect
filtered = np.zeros(N) # initialize array to store values
for i in range(N):
    if i > 1:
        filtered[i] = filtered[i-1] + alpha*(signal[i] - filtered[i-1])


fig = plt.figure()
ax1 = fig.add_subplot(311)
ax1.plot(t, pure)
ax1.set_xlabel('Time, (sec)')
ax1.set_ylabel('Amplitude, (m)')
ax1.set_title('5 Hz, Pure Signal')

ax2 = fig.add_subplot(312)
ax2.plot(t, signal)
ax2.set_xlabel('Time, (sec)')
ax2.set_ylabel('Amplitude, (m)')
ax2.set_title('Noisy Signal')

ax3 = fig.add_subplot(313)
ax3.plot(t, filtered)
ax3.set_xlabel('Time, (sec)')
ax3.set_ylabel('Amplitude, (m)')
ax3.set_title('Filtered Signal')

plt.tight_layout()
plt.show()
import numpy as np
import matplotlib.pyplot as plt

f1 = 5 # Hertz
w1 = 2*np.pi*f1 # angular frequency
f2 = 50 # Hertz
w2 = 2*np.pi*f2 # angular frequency

# Create an array of time points
N = 500
t = np.linspace(0,5,N)

# Create signals
pure = np.sin(w1*t) # pure sine wave
noise = np.sin(w2*t) + np.random.normal(0, 0.2, N) # Normally distributed random noise
 # 0   = mean of the normal distribution
 # 0.2 = standard deviation of the normal distribution
 # N   = number of elements in the array
signal = pure + noise # noisy sine wave

# Recursive low-pass filter
alpha = 0.2 # alpha closer to zero means stronger smoothing effect
filtered = np.zeros(N) # initialize array to store values
for i in range(N):
    if i > 1:
        filtered[i] = filtered[i-1] + alpha*(signal[i] - filtered[i-1])


fig = plt.figure()
ax1 = fig.add_subplot(311)
ax1.plot(t, pure)
ax1.set_xlabel('Time, (sec)')
ax1.set_ylabel('Amplitude, (m)')
ax1.set_title('5 Hz, Pure Signal')

ax2 = fig.add_subplot(312)
ax2.plot(t, signal)
ax2.set_xlabel('Time, (sec)')
ax2.set_ylabel('Amplitude, (m)')
ax2.set_title('Noisy Signal')

ax3 = fig.add_subplot(313)
ax3.plot(t, filtered)
ax3.set_xlabel('Time, (sec)')
ax3.set_ylabel('Amplitude, (m)')
ax3.set_title('Filtered Signal')

plt.tight_layout()
plt.show()
© 2019 GitHub, Inc.
```

