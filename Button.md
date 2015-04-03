### Button

Extends `android.widget.Button`. Supports the following attributes:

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

Defaults to:

    <style name="carbon_Button" parent="@android:style/Widget.Button">
        <item name="android:gravity">center_vertical|center_horizontal</item>
        <item name="android:paddingTop">0dp</item>
        <item name="android:paddingBottom">0dp</item>
        <item name="android:paddingLeft">@dimen/carbon_padding</item>
        <item name="android:paddingRight">@dimen/carbon_padding</item>
        <item name="android:minHeight">36dp</item>
        <item name="android:minWidth">88dp</item>
        <item name="android:background">?attr/carbon_colorPrimary</item>
        <item name="carbon_elevation">@dimen/carbon_elevationLow</item>
        <item name="carbon_touchMarginTop">6dp</item>
        <item name="carbon_touchMarginBottom">6dp</item>
        <item name="carbon_cornerRadius">2dp</item>
        <item name="android:textColor">@null</item>
        <item name="android:textAppearance">?attr/carbon_textAppearance_button_inverse</item>
    </style>