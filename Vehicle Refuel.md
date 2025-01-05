<link rel="stylesheet" href="style.css">

# **Vehicle Refuel**

## **Module Description**
Refuels synchronized vehicles on a repeatable timer.

## **Module Arguments**

### **Time Delay**
- **Description:**  
  Delay before the next refuel instance.
- **Default:**  
  `5 min`

---

### **Refuel Tickets**
- **Description:**
  How many times this module will refuel the vehicles.
- **Accepts:**  
  `Float`
- **Default:**  
  `1`

---

### **Refuel Immedicate When Triggered**
- **Description:**  
  When this module is triggered, it will immediately refuel the vehicle rather than waiting for the delay. Will then continue with delay if refuel count allows.
- **Default:**  
  `False`

## **Sync**

### **Accepted Objects**
- **Trigger** *(Optional)*
- **Vehicle(s)**

![](https://github.com/hypoxia125/Modules-Enhanced/wiki/img/VehicleRefuel-Sync.png)

## **Trigger Effects**

### **Activated**
- Activating the synced trigger will start the repeatable timer.

### **Deactivated**
- None