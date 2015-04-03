### CheckBox

Extends `android.widget.CheckBox`. Features material check and uncheck animation. Can be checked immediately using `setCheckedImmediate`. Supports the following attributes:

* [carbon_elevation](https://github.com/ZieIony/Carbon/wiki/elevation)
* [carbon_touchMargin](https://github.com/ZieIony/Carbon/wiki/touchMargin)
* [carbon_touchMarginTop](https://github.com/ZieIony/Carbon/wiki/touchMargin)
* [carbon_touchMarginBottom](https://github.com/ZieIony/Carbon/wiki/touchMargin)
* [carbon_touchMarginLeft](https://github.com/ZieIony/Carbon/wiki/touchMargin)
* [carbon_touchMarginRight](https://github.com/ZieIony/Carbon/wiki/touchMargin)
* [carbon_rippleColor](https://github.com/ZieIony/Carbon/wiki/ripple)
* [carbon_rippleStyle](https://github.com/ZieIony/Carbon/wiki/ripple)
* [carbon_rippleHotspot](https://github.com/ZieIony/Carbon/wiki/ripple)
* [carbon_cornerRadius](https://github.com/ZieIony/Carbon/wiki/corners)
* [carbon_textStyle](https://github.com/ZieIony/Carbon/wiki/text)
* [carbon_textAllCaps](https://github.com/ZieIony/Carbon/wiki/text)
* [carbon_inAnimation](https://github.com/ZieIony/Carbon/wiki/visibilityAnimation)
* [carbon_outAnimation](https://github.com/ZieIony/Carbon/wiki/visibilityAnimation)
* carbon_checkColor

##### carbon_checkColor

Attribute of type `color|reference` used to specify a color of the check box. Can be either a color value or a color selector.

Defaults to:

    <style name="carbon_CheckBox" parent="android:Widget.CompoundButton.CheckBox">
        <item name="android:paddingLeft">@dimen/carbon_padding</item>
        <item name="carbon_rippleColor">@null</item>
        <item name="android:textAppearance">?attr/carbon_textAppearance_body1</item>
        <item name="android:button">@null</item>
        <item name="android:drawablePadding">@dimen/carbon_paddingHalf</item>
        <item name="carbon_checkColor">@null</item>
        <item name="android:background">@null</item>
    </style>
