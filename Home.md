<img width="1776" height="220" alt="Ama Motion Automatiser Logo" src="https://github.com/user-attachments/assets/7ad13ea0-7f33-423a-a3f1-4c05c42cc742" />

> Coded by Amaryne B.

*A simple way to animate object motions in Unity. Heavily inspired by the [DoTween API](https://dotween.demigiant.com).*

<a name="Download"></a>
# [Download (Unity Package)](https://raw.github.com/TasDeNeige/AmaMotionAutomatiser/main/AmaMotionAutomatiser.unitypackage)
*This version was made primarily for Unity 6, but also works with older versions (such as Unity 2022).*
<br>

# Guide Overview
### Introduction
- [Install](#Introduction-Install)
- [General Knowledge](#Introduction-GeneralKnowledge)
- [How to use](#Introduction-HowToUse)

### Animations
- [Move](https://github.com/TasDeNeige/AmaMotionAutomatiser/wiki/Animations#Move)
- [Move UI](https://github.com/TasDeNeige/AmaMotionAutomatiser/wiki/Animations#Move-UI)
- [Rotate](https://github.com/TasDeNeige/AmaMotionAutomatiser/wiki/Animations#Rotate)
- [Scale](https://github.com/TasDeNeige/AmaMotionAutomatiser/wiki/Animations#Scale)
- [Fade](https://github.com/TasDeNeige/AmaMotionAutomatiser/wiki/Animations#Fade)
- [Shake](https://github.com/TasDeNeige/AmaMotionAutomatiser/wiki/Animations#Shake)

### Miscellaneous
- [Set Curve](https://github.com/TasDeNeige/AmaMotionAutomatiser/wiki/Miscellaneous#Set-Curve)
- [Snap to end value](https://github.com/TasDeNeige/AmaMotionAutomatiser/wiki/Miscellaneous#Snap-To-End-Value)
- [On Start](https://github.com/TasDeNeige/AmaMotionAutomatiser/wiki/Miscellaneous#On-Start)
- [On End](https://github.com/TasDeNeige/AmaMotionAutomatiser/wiki/Miscellaneous#On-End)
- [From](https://github.com/TasDeNeige/AmaMotionAutomatiser/wiki/Miscellaneous#From)
- [Set Delay](https://github.com/TasDeNeige/AmaMotionAutomatiser/wiki/Miscellaneous#Set-Delay)
- [Stop MA](https://github.com/TasDeNeige/AmaMotionAutomatiser/wiki/Miscellaneous#Stop-MA)
- [Stop All](https://github.com/TasDeNeige/AmaMotionAutomatiser/wiki/Miscellaneous#Stop-All)

<br><br><br><br>

# Introduction
<a name="Introduction-Install"></a>
## Install
In order to install the Ama Motion Automatiser to one of your project, please [download the package](#Download) available on this Github page.<br>
Dropping it in your Unity project should be enough to start using the AMA.

<a name="Introduction-GeneralKnowledge"></a>
## General Knowledge
AMA functions usually follow this pattern:<br>
```cs
transform.AMAmove(Axis.x,  // aka '_selectedAxis' -> Axis to animate on
                  1f,      // aka '_endPos' -> Final position
                  2f);     // aka '_duration' -> Animation duration
```
<br>
Features can be added to an animation. For more informations, please check the Miscellaneous section.

<a name="Introduction-HowToUse"></a>
## How to use
There are two main ways of using the AMA:
### 1) In code
At the top of your `.cs` file, add this line:
```cs
using AMA;
```
<br>

The Ama Motion Automatiser's **functions** are <ins>extension functions</ins>, which means they are to be called from a Unity Object.<br>
Example with the AMAMove function:
```cs
transform.AMAmove(Axis.x, 1f, 2f);
```
> *Here, the function is called via Unity's `Transform`. The functions available depends on the object's type (`Transform`, `Quaternion`, `Color`, ...).*<br>

**Features** are available to extend the control over your animation. They are <ins>extension functions</ins> of the Animation object.<br>
Example with adding a curve to the animation:
```cs
transform.AMAmove(Axis.x, 1f, 2f).SetCurve(Curves.Back_Out);
```

You can add as many feature as you want. (Feature order doesn't matter)
```cs
transform.AMAmove(Axis.x, 1f, 2f).From(Vector3.zero).SetCurve(Curves.Back_Out).SetDelay(5f);
```

### 2) With a component
Creating an animation can be as simple as adding a component to an object (directly inside Unity).<br>
Components are named `AMA Animation_<AnimationType>`.<br><br>

Every feature is available on the animation's component.<br>
<img width="410" height="427" alt="image" src="https://github.com/user-attachments/assets/9b00db11-7445-4449-843f-5da1239069fb" />
<br><br>
> [!WARNING]
> Make sure to use the right component for your animation needs. For example, some components work only with a `RectTransform`. 