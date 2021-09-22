## Android Renderer - Getting Started

The first step is to fetch the latest version of the TruexAdRenderer. The easiest way to add the TruexAdRenderer is via
Maven. The renderer will be maintained and distributed on Github.


### Adding the Renderer

Add the maven repository to your build.gradle

```
repositories {
    maven {
        url "https://s3.amazonaws.com/android.truex.com/maven"
    }
}
```

Add the TAR dependency to your project
```
    // We recommend using a specific version, but using the latest patch release for any critical hotfixes
    implementation 'com.truex:TruexAdRenderer-Mobile:2.0.+
```

#### Example app's build.gradle
See: https://github.com/socialvibe/truex-android-mobile-reference-app/blob/master/ReferenceApp/build.gradle

* * *

## Next Steps


### Integration Example

Here is [an example][example] of an android activity that uses the TruexAdRenderer.


[example]: https://github.com/socialvibe/truex-android-mobile-reference-app




