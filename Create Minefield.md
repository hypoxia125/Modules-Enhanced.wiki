<link rel="stylesheet" href="style.css">

# Create Minefield

## **Module Description**
Creates a minefield at the specified location. A preview is generated in **3DEN** to represent the mine density. It *does not* indicate the exact placement of mines at mission start.

---

## **Module Arguments**

### **Placed By**
- **Description:**  
  The team that has ownership of the created mines.  
- **Default:**  
  `UNKNOWN`

---

### **Mine Classes**
- **Description:**  
  Array of mine class names evenly distributed throughout the minefield.  
- **Accepts:**  
  Array of Strings  
- **Default:**  
  `["APERSMine"]`

---

### **Mine Density**
- **Description:**  
  Density of the mines, measured in **mines per 100 square meters**.  
- **Accepts:**  
  Positive Float  
- **Default:**  
  `10`

---

### **Mark On Map For**
- **Description:**  
  The sides that can view the minefield area on the map.  
- **Default:**  
  `None`

---

## **Sync**

### **Accepted Objects**
- **None**

---

## **Trigger Effects**
- **Not compatible with triggers.**
