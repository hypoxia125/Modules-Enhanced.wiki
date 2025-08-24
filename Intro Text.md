# Intro Text

## Module Description
Creates an intro typing text at bottom right of screen. Title, subtitle, and current time.

## Module Properties
See [[Module Properties]]

```
isGlobal = 1;
isTriggerActivated = 1;
isDisposable = 1;
is3DEN = 1;
```

## Module Arguments

### Title
- Description:  
  First line in the sequence.
- Accepts:  
  `String`
- Default:  
  `"Altis"`

### Title Font
- Description:  
  Font of the first line of the sequence. 
- Default:  
  `PuristaBold`

### Title Font Size
- Description:  
  Title font size.
- Accepts:  
  `Number`
- Default:  
  `"1"`

### Title Font Color
- Description:  
  Color of the title font.
- Default:  
  `White`

> [!NOTE]
> Further arguments are just repeats of these four corresponding to new lines.

## Object Synchronization

### Accepted Objects
- Trigger *(Optional)*  

## Trigger Effects

### Activation
- Activation of the synced trigger (or absence of one) activates the module.

### Deactivation
- Nothing 