You already have a (more or less complete) app based on the AppCompat library? Wonder how to convert it to Carbon and how much (or little) work that entails? Well, read on!

##General Steps
###1. Replace all ViewGroups/layouts with their Carbon counterpart. 
This enables shadows on contained views.
###2. Use Carbon views for shadows and/or ripples.
1. replace standard views with their Carbon counterparts.
2. let your custom views inherit from the Carbon counterparts instead of the standard views.
3. let your custom views implement the Carbon interfaces, if there is no Carbon view you can use directly. These interfaces include ShadowView, RippleView, TouchMarginView, StateAnimatorView, AnimatedView, CornerView (and others? -- either here or in the architecture documentation there should be an overview of of interfaces and their main use cases)

###3. Inherit your base theme from Carbon instead of AppCompat. 
The themes ```carbon_Theme.AppCompat.Light``` and ```carbon_Theme.AppCompat.Dark``` themselves inherit the Appcompat theme. The Carbon components use different attributes though. (There should be two lists here: one, that explains all styles and attributes of Appcompat that are ignored and may be or should be deleted and another one that lists all attributes of carbon. The latter list may be a separate page and should be linked from here)
Make sure to replace your base theme for all API versions, not just the basic version!
###4. Copy all used fonts in your project
###5. Style your project overwriting the carbon attributes.



##Hints/Reminders
* Views that draw a shadow must have a completely opaque background. Unset backgrounds (null), backgrounds set to the color transparent as well as semitransparent backgrounds will show the blackness of the shadow inside the view. On Lollipop devices this looks like a trapezoid shadow. On pre-Lollipop devices the whole view is greyish. To achieve seemingly transparent views use the color of whatever is behind the view, e.g. ```?android:attr/windowBackground```
* Views need space to have their shadow drawn. This can either be achieved by giving them a margin (but not a padding) or setting clipChildren of the surrounding ViewGroups/layouts to false.The margin required to display the shadow created by a view is equal to its Z-Value (elevation + translationZ)