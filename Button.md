_Extends [`android.widget.Button`](https://developer.android.com/reference/android/widget/Button.html). See [JavaDoc](http://zieiony.github.io/Carbon/javadoc/carbon/widget/Button.html)_

![Button](https://github.com/ZieIony/Carbon/blob/master/images/wiki/buttons.png)

Carbon version of android.widget.Button. Does not extend AppCompatButton. Supports shadows, ripples, animations and all other material features.

### Attributes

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
* [carbon_strokeWidth](https://github.com/ZieIony/Carbon/wiki/stroke)
* [carbon_stroke](https://github.com/ZieIony/Carbon/wiki/stroke)
* [carbon_fontPath](https://github.com/ZieIony/Carbon/wiki/text)
* [android:textStyle](https://github.com/ZieIony/Carbon/wiki/text)
* [carbon_htmlText](https://github.com/ZieIony/Carbon/wiki/text)
* [carbon_inAnimation](https://github.com/ZieIony/Carbon/wiki/visibilityAnimation)
* [carbon_outAnimation](https://github.com/ZieIony/Carbon/wiki/visibilityAnimation)
* [carbon_autoSizeText](https://github.com/ZieIony/Carbon/wiki/autoSize)
* [carbon_autoSizeMinTextSize](https://github.com/ZieIony/Carbon/wiki/autoSize)
* [carbon_autoSizeMaxTextSize](https://github.com/ZieIony/Carbon/wiki/autoSize)
* [carbon_autoSizeStepGranularity](https://github.com/ZieIony/Carbon/wiki/autoSize)

### Styles

    <style name="carbon_Button" parent="@android:style/Widget.Button">
        <item name="android:gravity">center_vertical|center_horizontal</item>
        <item name="android:paddingTop">0dp</item>
        <item name="android:paddingBottom">0dp</item>
        <item name="android:paddingLeft">@dimen/carbon_paddingHalf</item>
        <item name="android:paddingRight">@dimen/carbon_paddingHalf</item>
        <item name="android:minHeight">36dp</item>
        <item name="android:minWidth">88dp</item>
        <item name="carbon_elevation">@dimen/carbon_elevationButton</item>
        <item name="carbon_touchMarginTop">6dp</item>
        <item name="carbon_touchMarginBottom">6dp</item>
        <item name="carbon_cornerRadius">2dp</item>
        <item name="android:textColor">@null</item>
        <item name="android:textAppearance">?attr/carbon_textAppearanceButtonInverse</item>
        <item name="android:maxLines">1</item>
        <item name="android:background">@color/carbon_defaultColor</item>
        <item name="carbon_animateColorChanges">true</item>
        <item name="carbon_tint">@color/carbon_defaultIconColor</item>
        <item name="carbon_rippleColor">?attr/carbon_rippleColorInverse</item>

        <item name="carbon_autoSizeStepGranularity">1sp</item>
    </style>

    <style name="carbon_Button.Colored">
        <item name="android:background">@color/carbon_defaultColorPrimary</item>
    </style>

    <style name="carbon_Button.Inverse">
        <item name="android:background">?attr/colorControlNormal</item>
        <item name="android:textAppearance">?attr/carbon_textAppearanceButton</item>
        <item name="carbon_rippleColor">?attr/carbon_rippleColor</item>
    </style>

    <style name="carbon_Button.Colored.Inverse">
        <item name="android:textAppearance">?attr/carbon_textAppearanceButton</item>
        <item name="carbon_rippleColor">?attr/carbon_rippleColor</item>
    </style>

    <style name="carbon_Button.Flat">
        <item name="carbon_rippleColor">?attr/carbon_rippleColor</item>
        <item name="carbon_elevation">@dimen/carbon_elevationFlat</item>
        <item name="android:background">@null</item>
        <item name="android:textAppearance">?attr/carbon_textAppearanceButton</item>
    </style>

    <style name="carbon_Button.Flat.Colored">
        <item name="android:textColor">@color/carbon_defaultTextColorAccent</item>
    </style>

    <style name="carbon_Button.Flat.Colored.Inverse">
        <item name="android:textAppearance">?attr/carbon_textAppearanceButtonInverse</item>
        <item name="carbon_rippleColor">?attr/carbon_rippleColorInverse</item>
    </style>
