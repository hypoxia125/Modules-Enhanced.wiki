<link rel="stylesheet" href="style.css">

# Create Map Location

## Module Description
This module creates a baked in terrain location to the map.

## Module Properties

```
isGlobal = 2;
isTriggerActivated = 0;
isDisposable = 1;
is3DEN = 1;

canSetArea = 1;
canSetAreaShape = 1;
canSetAreaHeight = 1;
class AttributeValues {
    size3[] = {100, 100, -1};
    isRectangle = 0;
};
```

## Module Arguments

### **Name**
- **Description:**  
  The name of the location you wish to add.
- **Accepts**  
  `String`
- **Default:**  
  `"My Location"`

### **Type**
- **Description:**  
  Location Type. See: [A3 Wiki](https://community.bistudio.com/wiki/Location#Arma_3)
- **Default:**  
  `"Name"`

### **Importance**
- **Description:**  
  Sets the importance of a location. If you don't use any scripting for location importance values (most people won't), then don't worry about this.
- **Accepts:**  
  `Number`
- **Default:**  
  `1`

## Sync

### **Accepted Objects**
- **None**