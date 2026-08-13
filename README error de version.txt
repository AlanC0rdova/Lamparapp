2 issues were found when checking AAR metadata:



  1.  Dependency 'androidx.core:core:1.19.0' requires libraries and applications that

      depend on it to compile against version 37 or later of the

      Android APIs.



      :app is currently compiled against android-36.1.



      Recommended action: Update this project to use a newer compileSdk

      of 37.



      Note that updating a library or application's compileSdk (which

      allows newer APIs to be used) can be done separately from updating

      targetSdk (which opts the app in to new runtime behavior) and

      minSdk (which determines which devices the app can be installed

      on).



  2.  Dependency 'androidx.core:core-ktx:1.19.0' requires libraries and applications that

      depend on it to compile against version 37 or later of the

      Android APIs.



      :app is currently compiled against android-36.1.



      Recommended action: Update this project to use a newer compileSdk

      of 37.



      Note that updating a library or application's compileSdk (which

      allows newer APIs to be used) can be done separately from updating

      targetSdk (which opts the app in to new runtime behavior) and

      minSdk (which determines which devices the app can be installed

      on). 



error ocurre porque la librería androidx.core se actualizó automáticamente a la versión 1.19.0, la cual exige que el proyecto se compile usando el SDK versión 37 de Android.

solución

android {
    namespace = "com.ejemplo.lamparapp"
    compileSdk = 37 // <-- Cambia el número a 37

    defaultConfig {
        applicationId = "com.ejemplo.lamparapp"
        minSdk = 24
        targetSdk = 36 // targetSdk lo puedes dejar en 36 sin problemas
        ...
    }
}