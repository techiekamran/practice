last few lines of logs of 1st command
8081
info Starting the app on "emulator-5554"...
Starting: Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.shiaahumsafar.app/.MainActivity }
 BUNDLE  ./index.js 

 WARN  This method is deprecated (as well as all React Native Firebase namespaced API) and will be removed in the next major release as part of move to match Firebase Web modular SDK API. Please see migration guide for more details: https://rnfirebase.io/migrating-to-v22 Please use `getApp()` instead.
 LOG  Running "ShiaHumsafarApp" with {"rootTag":11}
 LOG  [2026-12-03T05:16:57.533Z] [INFO] App initialized

2: after running reverse port and run-android commnad

BUILD SUCCESSFUL in 5s
356 actionable tasks: 2 executed, 354 up-to-date
info Connecting to the development server...
info Starting the app on "emulator-5554"...
Starting: Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.shiaahumsafar.app/.MainActivity }
techiekamran@Kamrans-MacBook-Air matrimonial-mobile % 

adb logcat -c
adb logcat -v time | grep -iE "ReactNativeJS|Axios|Network|OkHttp|Exception|Error"
12-03 10:50:29.910 I/AdbWifiNetworkMonitor(  601): Wi-Fi network available
12-03 10:50:29.911 I/AdbWifiNetworkMonitor(  601): Received the same Wi-Fi SSID. Ignoring.
12-03 10:50:29.927 I/NullBinder( 1172): NullBinder for android.net.action.RECOMMEND_NETWORKS triggering remote TransactionTooLargeException due to Service without Chimera impl, calling uid: 1000, calling pid: 0
12-03 10:50:30.427 I/NearbySharing( 1172): Network state changed: NetworkState(isRestricted=false, isOnline=true, isCongested=false, isMetered=false, isWifiConnected=true)
12-03 10:50:32.917 I/AdbWifiNetworkMonitor(  601): Wi-Fi network available
12-03 10:50:32.917 I/AdbWifiNetworkMonitor(  601): Received the same Wi-Fi SSID. Ignoring.
12-03 10:50:32.942 I/NullBinder( 1172): NullBinder for android.net.action.RECOMMEND_NETWORKS triggering remote TransactionTooLargeException due to Service without Chimera impl, calling uid: 1000, calling pid: 0
12-03 10:50:33.441 I/NearbySharing( 1172): Network state changed: NetworkState(isRestricted=false, isOnline=true, isCongested=false, isMetered=false, isWifiConnected=true)
12-03 10:50:35.939 I/AdbWifiNetworkMonitor(  601): Wi-Fi network available
12-03 10:50:35.939 I/AdbWifiNetworkMonitor(  601): Received the same Wi-Fi SSID. Ignoring.
12-03 10:50:35.958 I/NullBinder( 1172): NullBinder for android.net.action.RECOMMEND_NETWORKS triggering remote TransactionTooLargeException due to Service without Chimera impl, calling uid: 1000, calling pid: 0
12-03 10:50:36.450 I/NearbySharing( 1172): Network state changed: NetworkState(isRestricted=false, isOnline=true, isCongested=false, isMetered=false, isWifiConnected=true)
12-03 10:50:38.951 I/AdbWifiNetworkMonitor(  601): Wi-Fi network available
12-03 10:50:38.951 I/AdbWifiNetworkMonitor(  601): Received the same Wi-Fi SSID. Ignoring.
12-03 10:50:38.966 I/NullBinder( 1172): NullBinder for android.net.action.RECOMMEND_NETWORKS triggering remote TransactionTooLargeException due to Service without Chimera impl, calling uid: 1000, calling pid: 0
12-03 10:50:39.465 I/NearbySharing( 1172): Network state changed: NetworkState(isRestricted=false, isOnline=true, isCongested=false, isMetered=false, isWifiConnected=true)
12-03 10:50:41.959 I/AdbWifiNetworkMonitor(  601): Wi-Fi network available
12-03 10:50:41.960 I/AdbWifiNetworkMonitor(  601): Received the same Wi-Fi SSID. Ignoring.
12-03 10:50:41.970 I/NullBinder( 1172): NullBinder for android.net.action.RECOMMEND_NETWORKS triggering remote TransactionTooLargeException due to Service without Chimera impl, calling uid: 1000, calling pid: 0
12-03 10:50:42.466 I/NearbySharing( 1172): Network state changed: NetworkState(isRestricted=false, isOnline=true, isCongested=false, isMetered=false, isWifiConnected=true)
12-03 10:50:44.967 I/AdbWifiNetworkMonitor(  601): Wi-Fi network available
12-03 10:50:44.967 I/AdbWifiNetworkMonitor(  601): Received the same Wi-Fi SSID. Ignoring.
12-03 10:50:44.984 I/NullBinder( 1172): NullBinder for android.net.action.RECOMMEND_NETWORKS triggering remote TransactionTooLargeException due to Service without Chimera impl, calling uid: 1000, calling pid: 0
12-03 10:50:45.481 I/NearbySharing( 1172): Network state changed: NetworkState(isRestricted=false, isOnline=true, isCongested=false, isMetered=false, isWifiConnected=true)
12-03 10:50:47.979 I/AdbWifiNetworkMonitor(  601): Wi-Fi network available
12-03 10:50:47.982 I/AdbWifiNetworkMonitor(  601): Received the same Wi-Fi SSID. Ignoring.
12-03 10:50:48.004 I/NullBinder( 1172): NullBinder for android.net.action.RECOMMEND_NETWORKS triggering remote TransactionTooLargeException due to Service without Chimera impl, calling uid: 1000, calling pid: 0
12-03 10:50:48.499 I/NearbySharing( 1172): Network state changed: NetworkState(isRestricted=false, isOnline=true, isCongested=false, isMetered=false, isWifiConnected=true)
12-03 10:50:50.998 I/AdbWifiNetworkMonitor(  601): Wi-Fi network available
12-03 10:50:50.998 I/AdbWifiNetworkMonitor(  601): Received the same Wi-Fi SSID. Ignoring.
12-03 10:50:51.026 I/NullBinder( 1172): NullBinder for android.net.action.RECOMMEND_NETWORKS triggering remote TransactionTooLargeException due to Service without Chimera impl, calling uid: 1000, calling pid: 0
12-03 10:50:51.526 I/NearbySharing( 1172): Network state changed: NetworkState(isRestricted=false, isOnline=true, isCongested=false, isMetered=false, isWifiConnected=true)
12-03 10:50:53.828 I/Nl80211Proxy(  601): Received NLMSG_ERROR with error 0 for message GenericNetlinkMsg{ nlHeader{StructNlMsgHdr{ nlmsg_len{56}, nlmsg_type{29()}, nlmsg_flags{5(NLM_F_REQUEST|NLM_F_ACK)}, nlmsg_seq{516}, nlmsg_pid{0} }}, genNlHeader{StructGenNlMsgHdr{ command{33}, version{1}, reserved{0} }}, attributes{[StructNlAttr{ nla_len{8}, nla_type{-32723}, nla_value{04000000}, }, StructNlAttr{ nla_len{8}, nla_type{3}, nla_value{10000000}, }, StructNlAttr{ nla_len{12}, nla_type{-32724}, nla_value{0800000085090000}, }, StructNlAttr{ nla_len{8}, nla_type{158}, nla_value{00000000}, }]} }
12-03 10:50:54.010 I/AdbWifiNetworkMonitor(  601): Wi-Fi network available
12-03 10:50:54.010 I/AdbWifiNetworkMonitor(  601): Received the same Wi-Fi SSID. Ignoring.
12-03 10:50:54.031 I/NullBinder( 1172): NullBinder for android.net.action.RECOMMEND_NETWORKS triggering remote TransactionTooLargeException due to Service without Chimera impl, calling uid: 1000, calling pid: 0
12-03 10:50:54.527 I/NearbySharing( 1172): Network state changed: NetworkState(isRestricted=false, isOnline=true, isCongested=false, isMetered=false, isWifiConnected=true)




<img width="348" height="764" alt="image" src="https://github.com/user-attachments/assets/89ee86a8-808e-43c8-93a4-43f0eb758a05" />
