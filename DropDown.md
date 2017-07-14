_Extends [`carbon.widget.EditText`](https://github.com/ZieIony/Carbon/wiki/EditText). See [JavaDoc](http://zieiony.github.io/Carbon/javadoc/index.html?carbon/widget/DropDown.html)_

![DropDowns](https://github.com/ZieIony/Carbon/blob/master/images/wiki/dropdowns.png)

Alternative to Android's Spinner. Shows menu matching the selected item.

### Attributes

* carbon_popupTheme

### Style

```xml
<style name="carbon_DropDown" parent="carbon_EditText">
    <item name="android:focusableInTouchMode">false</item>
    <item name="android:longClickable">false</item>
    <item name="android:cursorVisible">false</item>
    <item name="android:focusable">false</item>
    <item name="android:editable">false</item>
    <item name="android:maxLines">1</item>
    <item name="android:paddingBottom">0dp</item>
    <item name="android:background">@null</item>
    <item name="android:gravity">center_vertical</item>
    <item name="android:textAppearance">?attr/carbon_textAppearanceSubhead</item>
    <item name="carbon_popupTheme">?attr/carbon_dropDownPopupTheme</item>
</style>
```