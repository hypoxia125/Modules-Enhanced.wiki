<link rel="stylesheet" href="style.css">

# **Change Flag**

## **Module Description**
Changes the flag or flag texture when activated.

## **Module Arguments**

### **Mode**
- **Description:**  
  Changes if the flag should be fully replaced, or texture changed only.
- **Default:**  
  `Replace Flag Texture`

---

### **New Flag**
- **Description:**  
  Flag to replace current flag with.
- **Default:**  
  `MEH - Modules Enhanced`

---

### **Custom Texture Path**
- **Description:**  
  Path to custom texture.
- **Accepts:** 
  `String`
- **Default:**  
  `\z\meh\addons\common\data\textures\flags\flag_MEH_co.paa`

---

### Retain Variable Name**
- **Description:**  
  Retains variable name upon changing flags. Keeps user variable defined in Object:Init.VariableName in flag's attributes.
- **Default:**  
  `True`

## **Sync**

### **Accepted Objects**
- **Trigger** *(Optional)*
- **Flags(s)**

## **Trigger Effects**

### **Activated**
- Activating the synced trigger will change the flag.

### **Deactivated**
- None