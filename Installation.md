### Android Studio

Add the following line to dependencies:

```
compile 'tk.zielony:carbon:0.15.0.1'
```

Add data binding support to build.gradle. Carbon uses data binding for carbon.component:

```
android {
    ...

    dataBinding {
        enabled = true
    }
}
```
 
Carbon uses Java 1.8. Add language compatibility options to build.gradle:

```
android {
    ...

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}
```

In case of any problems with these check the sample app.

Use Carbon's themes. For example, declare your theme as:

```xml
<style name="AppTheme" parent="carbon_Theme.Light.NoActionBar"/>
```

Carbon adds large number of widget attributes and these themes are setting them correctly. Using regular themes may result in weird errors in widget initialization methods.

### ProGuard

To use Carbon with ProGuard add the following rules to ProGuard's config:

```
-keepclasseswithmembernames class * {
    native <methods>;
}

-keep class android.support.v8.renderscript.** { *; }

-dontwarn carbon.BR
-dontwarn carbon.internal**
-dontwarn java.lang.invoke**

-dontwarn android.databinding.**
-keep class android.databinding.** { *; }
```

### Eclipse

Eclipse is not supported, please give Android Studio a shot – it’s pretty good and has Eclipse key shortcuts as well!