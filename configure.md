# Configure

In this page, you can learn how to configure your development environment,  you need to complete four steps:

- Install software we need
- Add libraries to gradle
- Add permission in AndroidManifest.xml
- Set Android Studio and project

### Software

My computer running with Windows 10, but others are ok, please check:

- Help
  - About

to make sure that you have same Software

- Operation System: Windows 10
- IDE: Android Studio 3.5.3
- JRE: 1.8.0_202-release-1483-b03 amd64
- JVM: OpenJDK 64-Bit Server VM by JetBrains s.r.o

### Library

In this part, you can follow the information above, add libraries in gradle, you can add code in build.gradle and sync it to add libraries.

- commons io: 2.6
- jsch: 0.1.55
- okhttp3: 3.8.1

### Permission

In order to make app run normally, you must add those permission in `AndroidManifest.xml`.

- INTERNET
- WRITE_EXTERNAL_STORAGE
- MOUNT_UNMOUNT_FILESYSTEMS
- READ_EXTERNAL_STORAGE

### Setting

In this part, in order to supporting lambda and testing app in real phone , you must set Java version to 1.8.0 and disable testOnly.

#### Set compatibility

- File
  - Project Structure
    - Modules
      - Source compatibility: 1.8(Java8)
      - Target compatibility: 1.8(Java8)

#### TestOnly

add this code to `gradle.properties`: to let the project can be test in your phone

```
android.injected.testOnly=false
```