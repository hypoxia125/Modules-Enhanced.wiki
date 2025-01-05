<link rel="stylesheet" href="style.css">

# **Multiplayer Sync**

## **Module Description**

Disables players until the required player count is loaded and spawned. This is so any scripted elements can be experienced by all players, no matter their load times.

## **Module Arguments**

### **Minimum Players**
- **Description:**  
  Minimum players to start the game.
- **Accepts:**  
  `Integer`
- **Default:**  
  `1`

---

### **Timeout**
- **Description:**  
  Max time to wait before starting mission.
- **Accepts:**  
  `Float`
- **Default:**  
  `30`

---

### **Variable To Set**
- **Description:**  
  The variable to set to `True` when sync is complete. Use this variable to start your mission scripts.

  Example:
  
  `waitUntil { missionNamespace getVariable ["MyVariable", false] };`
- **Accepts:**  
  `Code`
- **Default:**  
  `MEH_Modules_MPSync_SyncComplete`

## **Sync**

### **Accepted Objects**
- **Vehicle(s)**

## **Trigger Effects**
- Not compatible with triggers.