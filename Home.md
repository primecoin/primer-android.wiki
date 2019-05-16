### Current Build Instructions (As of May 2019)

```
git clone ssh://git@github.com/primecoin/primer-android
cd primer-android
```
Master branch is now at the last known good commit consistent with the submodule primerj.  
**Note: proper setup of ssh access to github is required.**
```
cd primerj
git submodule init
git submodule update
```
Then proceed with Android Studio build.  
**NOTE: Android Studio 3.1.4 is known to work. Latest has compatibility issues.**
