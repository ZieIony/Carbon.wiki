### carbon_touchMargin

Methods: View.get/setTouchMargin(Rect), View.setTouchMargin(int,int,int,int)

Type: dimension

Used for specifying additional touch margin. Each view with touch margin will be touchable outside its bounds (only inside its direct parent). Does not affect view's layouting. It's possible to set margins on selected edges using `carbon_touchMarginTop`, `carbon_touchMarginBottom`, `carbon_touchMarginLeft`, `carbon_touchMarginRight`.

Can be used to create a touch target as described in Material Design guidelines:

![touch margin](http://material-design.storage.googleapis.com/publish/v_2/material_ext_publish/0Bx4BSt6jniD7SVdWa0o3WW8yLXc/components_buttons_keyline1.png)