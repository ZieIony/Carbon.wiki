### Android Studio

Add the following line to dependencies:

    compile 'tk.zielony:carbon:0.13.0'
    
And these two lines to android/defaultConfig:

    renderscriptTargetApi 20
    renderscriptSupportModeEnabled true

RenderScript API 21+ is not supported on older platforms. Using newer API will result in compilation error:

    Renderscript support mode is not currently supported with renderscript target 21+
    
In case of any problems with these check the sample app.

Use Carbon's themes. For example, declare your theme as:

    <style name="AppTheme" parent="carbon_Theme.Light.NoActionBar"/>

Carbon adds large number of widget attributes and these themes are setting them correctly. Using regular themes may result in weird errors in widget initialization methods.

### ProGuard

To use Carbon with ProGuard you have to add the following rules to ProGuard's config:

    -keepclasseswithmembernames class * {
        native <methods>;
    }

    -keep class android.support.v8.renderscript.** { *; }

### Eclipse

Eclipse is not directly supported, but it's possible to use Carbon with Eclipse.

 - Download [.zip package](https://github.com/ZieIony/Carbon/releases) and extract it.
 - Create an Eclipse library project using that code.
 - Change the namespace, because 'carbon' is too short for Eclipse – you can change it to 'tk.zielony.carbon' for example.
 - Add all Carbon dependencies listed in build.gradle.
 - Set this project as a dependency for your app.

Alternatively you can try to use one of the Gradle/Maven plugins for Eclipse or try Android Studio – it’s pretty good and has Eclipse key shortcuts as well!

### Recent builds

There is a way to use builds which are not officially released yet. Simply use jitpack.io - a great tool for packaging and importing github repositories. For example to import commit '9e465d4f1a' apply instructions from the following link:

https://jitpack.io/#ZieIony/Carbon/9e465d4f1a