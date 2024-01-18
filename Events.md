***
>  ## Hud Visibility

Thanks to this effect, the entire hud interface disappears in a certain amount of time that you write in Value

> Syntax

`Value-1 = [Visibility (Show/Hide) ]
Value-2 = [FadeTime (in seconds) ]`

> Example

`Value-1 = hide ,
Value-2 = 0.5`
***
>  ## Hud Rotate

This effect allows you to rotate the entire screen without problems.

> Syntax

`Value-1 = [Degrees (this event rotates by the number of degrees specified DOES NOT SET.)]
Value-2 = [Time (in Seconds)]`

> Example

`Value-1 = 90 ,
Value-2 = 1.5`
***
> ## Zoom

Allows you to zoom in or out of the camera.

> Syntax

`Value-1 = [Scale Zoom]
Value-2 = [Time Zoom]`

> Example

`Value-1 = 1 ,
Value-2 = 0.07`
***
> ## Screen Shake

allows you to shake the screen

`Value-1 = [Shake Radius] Value-2 = [Shake Time in miliseconds]`

> Example

`Value-1 = 350 , Value-2 = 160`
***
> ## Move Object

Allows you to move objects with a specific ID that are on the scene

`Value-1 = [Object ID] Value-2 = [X,Y,Time in miliseconds]`

> Example

`Value-1 = 1 , Value-2 = 250,250,500`
***
> ## Play Sounds

Allows you to play sounds from a track 

`Value-1 = [File path] Value-2 = [none]`

> Example

`Value-1 = assets/sounds/ExampleSound.ogg , Value-2 = `
***
> ## Camera Follow

Allows the camera to move to a specific Camera Point. Camera points you create in a scene. 

`Value-1 = [Camera Point ID] Value-2 = [Move Time in miliseconds]`

> Example

`Value-1 = 1 , Value-2 = 250`
***
> ## Object Visibility

Allows you to hide or show objects with a specific ID

`Value-1 = [Object ID] Value-2 = [(Show/Hide),FadeTime in miliseconds]`

> Example

`Value-1 = 1, Value-2 = show,250`
***
> ## Object Color

Allows you to recolor an object to a specific color

`Value-1 = [Object ID] Value-2 = [RGB Colors]`

> Example

`Value-1 = 1, Value-2 = 255,182,0`
***
> ## Object Effect

Allows you to give a specific effect with specific parameters to an object with a specific ID

`Value-1 = [Object ID] Value-2 = [Effect,Parametr Name,Parametr Value]`

> Example

`Value-1 = 1, Value-2 = Bloom,exponent,1.5`
***
> ## Screen BumpLight

Allows you to give a specific effect with specific parameters to an object with a specific ID

`Value-1 = [Duration in miliseconds] Value-2 = [RGB colors]`

> Example

`Value-1 = 250, Value-2 = 255,182,0`
***
> ## Animation (UNCONFIRMED)

Allows you to create animations from objects on the stage 

`Value-1 = [Animation File path] Value-2 = [none]`

> Example

`Value-1 = assets/animations/example.anim, Value-2 = `
***

