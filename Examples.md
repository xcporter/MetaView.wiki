```kotlin
//  Minimum default
generateUml {
    classTree {}
}
```

```kotlin
//    Select only one submodule from multiplatform project
generateUml {
    classTree {
        outputFile = "common.md"
        target = file(projectDir.path + "/src/commonMain")
    }
    functionTree {
        target = file(projectDir.path + "/src/commonMain")
    }
}
```

```kotlin
//    Ignore Generic parents in a Kotlin React project
generateUml {
    classTree {
        splitDelegates = ["RComponent"]
        ignoreDelegates = ["RProps", "RState"]
        style = ["skinparam BackgroundColor LightBlue"]
    }
}
```