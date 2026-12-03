adb logcat -c
adb logcat -v time | grep -iE "ReactNativeJS|Calling login|Login API|OkHttp|Axios|Network"
