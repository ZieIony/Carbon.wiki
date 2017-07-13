### Android Studio

Add the following line to dependencies:

    compile 'tk.zielony:carbon:0.14.0'

Add data binding support to build.gradle. Carbon uses data binding for carbon.component:

    android {
        ...

        dataBinding {
            enabled = true
        }
    }
    
If you wish to use hardware-accelerated shadows on pre-Lollipop, add these two lines to android/defaultConfig:

    renderscriptTargetApi 20
    renderscriptSupportModeEnabled true

RenderScript API 21+ is not supported on older platforms. Using newer API will result in compilation error:

    Renderscript support mode is not currently supported with renderscript target 21+
    
In case of any problems with these check the sample app.

Use Carbon's themes. For example, declare your theme as:

```xml
<style name="AppTheme" parent="carbon_Theme.Light.NoActionBar"/>
```

Carbon adds large number of widget attributes and these themes are setting them correctly. Using regular themes may result in weird errors in widget initialization methods.

### ProGuard

To use Carbon with ProGuard you have to add the following rules to ProGuard's config:

    -keepclasseswithmembernames class * {
        native <methods>;
    }

    -keep class android.support.v8.renderscript.** { *; }

### Eclipse

Eclipse is not supported, please give Android Studio a shot – it’s pretty good and has Eclipse key shortcuts as well!