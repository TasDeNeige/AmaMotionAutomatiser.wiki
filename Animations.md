# Animations
<a name="Animations-Move"></a>
## Move  

![AMAMove_Showcase](https://github.com/user-attachments/assets/e2a8dce1-2da9-44fa-9727-75f2bb1b6fd6)

`AMAmove` is used to move an object via its `transform`'s position.<br><br>
***Code usage:***<br>
Multiple versions are available, depending on your needs:<br>
| Function name  | Value changed |
| ------------- | ------------- |
| `AMAmove`  | `transform.position`  |
| `AMAlocalMove`  | `transform.localPosition`  |<br>

*Example:*
```cs
transform.AMAmove(Axis.x,  // aka '_selectedAxis' -> Axis to animate on | AMA.Axis
                  1f,      // aka '_endPos' -> Final position | float or Vector3
                  2f);     // aka '_duration' -> Animation duration | float
```
> [!TIP]
> In code, the `_endPos` parameter can be either a `float` or a `Vector3`!<br>

***Version with component:***<br>
<img width="410" height="427" alt="image" src="https://github.com/user-attachments/assets/9b00db11-7445-4449-843f-5da1239069fb" />


<br><br>
<a name="Animations-MoveUI"></a>
## Move UI

![AMAMoveUI_Showcase](https://github.com/user-attachments/assets/2254383e-1118-4b42-baaa-3de71a8cf360)

`AMAmove` is used to move an object via its `rectTransform`'s position.<br><br>
***Code usage:***<br>
Multiple versions are available, depending on your needs:<br>
| Function name  | Value changed |
| ------------- | ------------- |
| `AMAmove`  | `rectTransform.position`  |
| `AMAlocalMove`  | `rectTransform.localPosition`  |
| `AMAanchoredPosMove`  | `rectTransform.anchoredPosition`  |
| `AMAanchoredPos3dMove`  | `rectTransform.anchoredPosition3D`  |

*Example:*
```cs
GetComponent<RectTransform>().AMAanchoredPosMove(Axis.x,  // aka '_selectedAxis' -> Axis to animate on | AMA.Axis
                                                 1f,      // aka '_endPos' -> Final position | float or Vector3
                                                 2f);     // aka '_duration' -> Animation duration | float
```
> [!TIP]
> In code, the `_endPos` parameter can be either a `float` or a `Vector3`!<br>

***Version with component:***<br>
<img width="429" height="429" alt="image" src="https://github.com/user-attachments/assets/9be97c72-62b3-4d37-960e-cabbd2fef343" />

<br><br>
<a name="Animations-Rotate"></a>
## Rotate

![AMARotate_Showcase](https://github.com/user-attachments/assets/d8397270-7029-4a2b-8598-c5129d607677)

`AMArotate` is used to rotate an object via its `transform`'s rotation.<br><br>
***Code usage:***<br>
Multiple versions are available, depending on your needs:<br>
| Function name  | Value changed |
| ------------- | ------------- |
| `AMArotate`  | `transform.rotation`  |
| `AMArotateEuler`  | `transform.rotation.eulerAngles`  |
| `AMAlocalRotate`  | `transform.localRotation`  |
| `AMAlocalRotateEuler`  | `transform.localRotation.eulerAngles`  |

*Example:*
```cs
transform.AMArotate(Axis.x,  // aka '_selectedAxis' -> Axis to animate on | AMA.Axis
                    1f,      // aka '_endRotation' -> Final rotation | float or Quaternion
                    2f);     // aka '_duration' -> Animation duration | float
```
> [!TIP]
> In code, the `_endPos` parameter can be either a `float` or a `Quaternion`/`Vector3`!<br>

***Version with component:***<br>
<img width="430" height="447" alt="image" src="https://github.com/user-attachments/assets/072f1cdd-2552-4a1e-96d7-03d5e362540a" />

<br><br>
<a name="Animations-Scale"></a>
## Scale

![AMAScale_Showcase](https://github.com/user-attachments/assets/1bcc63ae-a907-497b-b5c5-2a36153847b7)

`AMAscale` is used to scale an object via its `transform`'s scale.<br><br>
***Code usage:***<br>
*Example:*
```cs
transform.AMAscale(Axis.x,  // aka '_selectedAxis' -> Axis to animate on | AMA.Axis
                   1f,      // aka '_endScale' -> Final scale | float or Vector3
                   2f);     // aka '_duration' -> Animation duration | float
```
> [!TIP]
> In code, the `_endPos` parameter can be either a `float` or a `Vector3`!<br>

***Version with component:***<br>
<img width="430" height="409" alt="image" src="https://github.com/user-attachments/assets/7766099c-966e-48dd-b2e0-5bdbf5cbe591" />

<br><br>
<a name="Animations-Fade"></a>
## Fade

![AMAFade_Showcase](https://github.com/user-attachments/assets/923135d4-06ec-4fd2-bd91-ce5eb9d0510c)

`AMAfade` is used to fade a component's color between two colors.<br>
You can fade color on `UnityEngine.UI.Image`, `TMPro.TMP_Text` and `Material`.<br>
Fading on **alpha only** is also possible thanks to the `AMAfadeAlpha` function.<br><br>

***Code usage:***<br>
Multiple versions are available, depending on your needs:<br>
| Function name  | Value changed |
| ------------- | ------------- |
| `AMAfade`  | `Material.color` or `UnityEngine.UI.Image.color` or `TMP_Text.color`  |
| `AMAfadeAlpha`  | `Material.color.a` or `UnityEngine.UI.Image.color.a` or `TMP_Text.color.a`  |

*Example:*
```cs
image.AMAfade(Color.red,  // aka '_endColor' -> Final color | UnityEngine.Color
              2f);        // aka '_duration' -> Animation duration | float
```

***Version with component:***<br>
<img width="429" height="319" alt="image" src="https://github.com/user-attachments/assets/ed606700-bf6e-4c06-98e5-65ab3661f3af" />

<br><br>
<a name="Animations-Shake"></a>
## Shake

![AMAShake_Showcase](https://github.com/user-attachments/assets/f06360b5-bc43-4c8e-a516-0b831fee4aa9)

`AMAshake` is used to create a 'shake' effect on an object's `transform`'s position.<br>
This function comes with two more parameters, such as the Shake Radius and the Delay Between Shakes.<br><br>

***Code usage:***<br>
*Example:*
```cs
transform.AMAshake(Axis.All,  // aka '_selectedAxis' -> Axis to animate on | AMA.Axis
                   5f,        // aka '_shakeRadius' -> Radius in which the object can be shaken in | float
                   2f,        // aka '_duration' -> Animation duration | float
                   0.01f);    // OPTIONAL, default = 0.0f | aka '_delayBetweenShakes' -> Delay between each shake | float
```

***Version with component:***<br>
<img width="431" height="342" alt="image" src="https://github.com/user-attachments/assets/704d1341-c556-4bc9-83b7-7627abe20470" />