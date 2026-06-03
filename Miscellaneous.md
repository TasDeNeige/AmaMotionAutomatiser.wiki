<a name="Misc-SetCurve"></a>
## Set Curve
`.SetCurve` is an **extension method** of the Animation object.<br>
This function sets the curve used to moderate the animation's movement.<br><br>

Robert Penner's curves are predefined in the AMA and are available to use. They are stored in the `AMA.Axis` enum.<br>
You can also use custom curves for animations thanks to Unity's `AnimationCurve`.

***Code usage:***<br>
```cs
transform.AMAmove(Axis.x, 1f, 2f).SetCurve(Curves.Back_Out); // aka '_curve' -> Selected curve | AMA.Curves or UnityEngine.AnimationCurve
```

***Version with component:***<br>
<img width="431" height="427" alt="image" src="https://github.com/user-attachments/assets/92df59ca-faa2-47ec-a70e-a37eb7446d85" />
<br><br>
A Curve Selector is also available with the 'Select curve' button for easier preview.<br>
<img width="686" height="537" alt="image" src="https://github.com/user-attachments/assets/3d0a61bc-6b6c-4117-9fc8-81c1fc9d4888" />



<br><br><br>
<a name="Misc-SnapEndValue"></a>
## Snap to end value
`_snapToEndValue` is an **optional argument** present at the end of every AMA animation function.<br>
It is used to <ins>force apply</ins> the animation's end value to the object when the animation ends.<br>

> [!IMPORTANT]
> This variable is defaulted to true.

***Code usage:***<br>
```cs
transform.AMAmove(Axis.x, 1f, 2f, false); // aka '_snapToEndValue' -> Snaps to end value | bool
```

***Version with component:***<br>
<img width="430" height="425" alt="image" src="https://github.com/user-attachments/assets/9e4d8b79-9bdd-444d-ba1a-0ad5fbf3e873" />

<br><br><br>
<a name="Misc-OnStart"></a>
## On Start
`.OnStart` is an **extension method** of the Animation object.<br>
This method calls a **given function** when the **animation starts**.
> [!NOTE]
> If the animation has a delay, it will be considered as 'started' when **the delay ends**.

***Code usage:***<br>
```cs
transform.AMAmove(Axis.x, 1f, 2f).OnStart(() => Debug.Log("Hello world!")); // aka '_action' -> Function to call | AMA.MAfunction (delegate void)
```

***Version with component:***<br>
<img width="429" height="523" alt="image" src="https://github.com/user-attachments/assets/faf372eb-1d34-4c20-b6e9-924652307f55" />

<br><br><br>
<a name="Misc-OnEnd"></a>
## On End
`.OnEnd` is an **extension method** of the Animation object.<br>
This method calls a **given function** when the **animation ends**.

***Code usage:***<br>
```cs
transform.AMAmove(Axis.x, 1f, 2f).OnEnd(() => Debug.Log("Hello world!")); // aka '_action' -> Function to call | AMA.MAfunction (delegate void)
```

***Version with component:***<br>
<img width="429" height="527" alt="image" src="https://github.com/user-attachments/assets/74c08aa2-5e7c-49c7-ab99-fed355030576" />

<br><br><br>
<a name="Misc-From"></a>
## From
`.From` is an **extension method** of the Animation object.<br>
This method changes the **starting value** of the animation. It overrides whatever the initial value is.

***Code usage:***<br>
```cs
transform.AMAmove(Axis.x, 1f, 2f).From(Vector3.zero);
```
> [!WARNING]
> For now, the value to give to the `.From` method depends on the Animated Object's type.<br>
> e.g. for `AMAmove` it's a `Vector3`

***Version with component:***<br>
<img width="428" height="424" alt="image" src="https://github.com/user-attachments/assets/1243ea2e-12be-4f34-8482-59ee09fe9f0d" />

<br><br><br>
<a name="Misc-SetDelay"></a>
## Set Delay
`.SetDelay` is an **extension method** of the Animation object.<br>
This method **adds a delay** to the animation. It is counted in seconds.
> [!NOTE]
> Delaying an animation will also delay the `OnStart` function call.

***Code usage:***<br>
```cs
transform.AMAmove(Axis.x, 1f, 2f).SetDelay(4f); // aka '_delay' -> Seconds to wait for | float
```

***Version with component:***<br>
<img width="428" height="443" alt="image" src="https://github.com/user-attachments/assets/6cb038c4-87db-4cd9-8525-31187af7575a" />

<br><br><br>
<a name="Misc-StopMA"></a>
## Stop MA
`.StopMA` is an **extension method** of a Unity Object.<br>
This method **stops every animation** attached to this object.

***Code usage:***<br>
```cs
transform.StopMA();
```

<br><br><br>
<a name="Misc-StopAll"></a>
## Stop All
`.StopAll` is a **method**.<br>
This method **stops every animation**.