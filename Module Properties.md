# Module Properties

## isGlobal
```
0: Server Only
1: Server + Client
2: Server + Client Persistent (JIP)
```

## isTriggerActivated
```
0: Not Trigger Activated
1: Trigger Activated
```
> [!NOTE]
> Just because it says trigger activated does NOT mean that a trigger is required. If no trigger is provided, the module will execute upon initialization.

## isDisposable
```
0: Module remains after execution
1: Module may be removed after execution
```

## canSetArea
```
0: Setting area size is not allowed in 3DEN editor
1: Area can be changed in 3DEN editor
```

## canSetAreaShape
```
0: Setting area shape (Rectangle | Ellipses) is not allowed in 3DEN editor
1: Shape of the area can be changed in 3DEN editor
```

`isDisposable` does **not** by itself guarantee repeatable trigger behavior. Check
the individual module implementation and its trigger handling.

## AttributeValues
#### Size3
- a, b, c values corresponding to the width, length, and height of the area

> [!NOTE]
> A `c` value of -1 will make the height infinite

#### isRectangle
```
0: Ellipse
1: Rectangle
```
