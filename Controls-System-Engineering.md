# **Ishmael Rogers**
## **Robotics Engineer, Infinitely Deep Robotics Group** (www.idrg.io)
# **Control Systems Engineering (2019)**
Controls Systems is a multi-disciplinary topic rooted in engineering and applied mathematics
design systems. They are predictable systems and desire responses to an input.
In robotics, there are movement commands such as: yaw, pitch, roll, and speed control.
## **Open-loop Control**

Open loop control systems do not have sensors that measure the output of the system and lack the capability to correct errors within the system. For example, the performance of a household toaster does not directly measure "how well" the toast is cooked. The operator of the toaster simply inputs the desired heat and time settings and the toaster carries out those commands regardless of the state of the toast inside. In a simple system, this behavior is tolerable but, for a more complex system with mission critical tasks, we must develop a way for the system to monitor its own performance and correct errors due to disturbances.

~~~ python
#The following code creates an open loop controller

class Open_Controller:
    # the class initalization
    def __init__(self, start_time = 0):
        
        # Class variable to store the start time
        self.start_time_ = start_time
        
        # Class variable to store the control effort
        self.u = 0
        
        # Class variable to store the last timestamp
        self.last_timestamp_ = 0
        
        # Class variable to store our set point
        self.set_point_ = 0
        
        # Class variable to all applied control efforts!
        self.effort_applied = []

    # Set the controlled variables set point
    def setTarget(self, target):
        self.set_point_ = float(target)
     
    # Set the desired control effort   
    def setControlEffort(self, control_effort):
        self.u = float(control_effort)

    # Retrive the current control effort
    def getControlEffort(self,time):
        # Store the last time stamp!
        self.last_timestamp_ = time
        
        # Store control effort applied!
        self.effort_applied.append(self.u)
        
        return self.u
~~~
