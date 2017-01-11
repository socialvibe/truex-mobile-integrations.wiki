## Android Renderer - Getting Started

The first step is to fetch the latest version of the TruexAdRenderer. The easiest way to add the TruexRenderer as a
dependency is via Maven. The renderer will be maintained and distributed via Github.


### Adding the Renderer Dependency

In your app's `build.gradle`:

1. Under `repositories`, add a new maven entry with the url: <https://raw.github.com/socialvibe/truex-mobile-integrations/android>
2. Under `dependencies`, add `compile 'com.truex.TruexAdRenderer:1.0.0'`


#### Sample app's build.gradle

```
apply plugin: 'com.android.application'

android {
    compileSdkVersion 25
    buildToolsVersion "23.0.3"
    defaultConfig {
        applicationId "com.example.demoapp"
        minSdkVersion 17
        targetSdkVersion 25
        versionCode 1
        versionName "1.0"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}

repositories {
    maven {
        url "https://raw.github.com/socialvibe/truex-mobile-integrations/android"
    }
}

dependencies {
    compile fileTree(include: ['*.jar'], dir: 'libs')
    compile 'com.android.support:appcompat-v7:25.1.0'
    compile 'com.truex:TruexAdRenderer:1.0.0'
}
```

* * *

## Next Steps


### Integration Example

Here is [an example][example] of an android activity that uses the TruexAdRenderer.


### API Documentation

The [API Doc][api] outlines all of the publicly accessible methods on the renderer. For more detail on when certain
methods should be called, please refer to the *Proposed DeltaRenderer* documentation created by Jesse Albini.


[example]: https://github.com/socialvibe/truex-mobile-integrations/wiki/Android-Integration-Example
[api]: https://github.com/socialvibe/truex-mobile-integrations/wiki/Android-API




