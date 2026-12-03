adb logcat -c
adb logcat -v time | grep -iE "ReactNativeJS|Calling login|Login API|OkHttp|Axios|Network" 

12-03 11:19:48.360 I/AdbWifiNetworkMonitor(  601): Wi-Fi network available
12-03 11:19:48.360 I/AdbWifiNetworkMonitor(  601): Received the same Wi-Fi SSID. Ignoring.
12-03 11:19:48.381 I/NullBinder( 1172): NullBinder for android.net.action.RECOMMEND_NETWORKS triggering remote TransactionTooLargeException due to Service without Chimera impl, calling uid: 1000, calling pid: 0
12-03 11:19:48.877 I/NearbySharing( 1172): Network state changed: NetworkState(isRestricted=false, isOnline=true, isCongested=false, isMetered=false, isWifiConnected=true)
12-03 11:19:50.938 D/ConnectivityService(  601): requestNetwork for uid/pid:10168/3284 activeRequest: null callbackRequest: 4344 [NetworkRequest [ REQUEST id=4345, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10168 RequestorUid: 10168 RequestorPkg: com.android.chrome UnderlyingNetworks: Null] ]] callback flags: 0 order: 2147483647 isUidTracked: false declaredMethods: AVAIL|LOST
12-03 11:19:50.938 D/WifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4345, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10168 RequestorUid: 10168 RequestorPkg: com.android.chrome UnderlyingNetworks: Null] ]
12-03 11:19:50.938 D/UntrustedWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4345, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10168 RequestorUid: 10168 RequestorPkg: com.android.chrome UnderlyingNetworks: Null] ]
12-03 11:19:50.939 D/OemPaidWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4345, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10168 RequestorUid: 10168 RequestorPkg: com.android.chrome UnderlyingNetworks: Null] ]
12-03 11:19:50.939 D/MultiInternetWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4345, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10168 RequestorUid: 10168 RequestorPkg: com.android.chrome UnderlyingNetworks: Null] ]
12-03 11:19:51.364 I/AdbWifiNetworkMonitor(  601): Wi-Fi network available
12-03 11:19:51.364 I/AdbWifiNetworkMonitor(  601): Received the same Wi-Fi SSID. Ignoring.
12-03 11:19:51.378 I/NullBinder( 1172): NullBinder for android.net.action.RECOMMEND_NETWORKS triggering remote TransactionTooLargeException due to Service without Chimera impl, calling uid: 1000, calling pid: 0
12-03 11:19:51.872 I/NearbySharing( 1172): Network state changed: NetworkState(isRestricted=false, isOnline=true, isCongested=false, isMetered=false, isWifiConnected=true)
12-03 11:19:53.497 D/nativeloader(21556): InitLlndkLibrariesProduct: libEGL.so:libGLESv1_CM.so:libGLESv2.so:libGLESv3.so:libRS.so:libandroid_net.so:libapexsupport.so:libavf.so:libbinder_ndk.so:libc.so:libcamera_metadata.so:libcgrouprc.so:libclang_rt.asan-aarch64-android.so:libclang_rt.hwasan-aarch64-android.so:libcom.android.tethering.connectivity_native.so:libdl.so:libft2.so:liblog.so:libm.so:libmediandk.so:libnativewindow.so:libneuralnetworks.so:libnpumanager.so:libselinux.so:libsync.so:libvendorsupport.so:libvndksupport.so:libvulkan.so:libwrapfd.so
12-03 11:19:54.200 D/ConnectivityService(  601): requestNetwork for uid/pid:10163/21556 activeRequest: null callbackRequest: 4347 [NetworkRequest [ REQUEST id=4348, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]] callback flags: 0 order: 2147483647 isUidTracked: false declaredMethods: AVAIL|LOSING|LOST|UNAVAIL|NC|LP|BLK
12-03 11:19:54.201 D/WifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4348, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]
12-03 11:19:54.201 D/UntrustedWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4348, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]
12-03 11:19:54.201 D/OemPaidWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4348, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]
12-03 11:19:54.201 D/MultiInternetWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4348, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]
12-03 11:19:54.548 W/chromium(21556): [WARNING:android_webview/browser/network_service/net_helpers.cc:137] HTTP Cache size is: 20971520
12-03 11:19:54.797 I/HttpEngBuilderWrap(21556): NetworkQualityEstimator is unsupported when HttpEngineNativeProvider is used
12-03 11:19:54.801 D/ConnectivityService(  601): requestNetwork for uid/pid:10163/21556 activeRequest: null callbackRequest: 4349 [NetworkRequest [ REQUEST id=4350, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]] callback flags: 0 order: 2147483647 isUidTracked: false declaredMethods: AVAIL|LOST|NC|LP
12-03 11:19:54.806 D/WifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4350, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]
12-03 11:19:54.806 D/UntrustedWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4350, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]
12-03 11:19:54.806 D/OemPaidWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4350, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]
12-03 11:19:54.806 D/MultiInternetWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4350, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]
12-03 11:19:55.197 I/ReactNativeJS(19651): Running "ShiaHumsafarApp" with {"rootTag":41}
12-03 11:19:55.276 D/WM-WorkConstraintsTrack(21556): NetworkRequestConstraintController register shared callback
12-03 11:19:55.276 D/ConnectivityService(  601): requestNetwork for uid/pid:10163/21556 activeRequest: null callbackRequest: 4352 [NetworkRequest [ REQUEST id=4353, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]] callback flags: 0 order: 2147483647 isUidTracked: false declaredMethods: AVAIL|LOST|NC|BLK
12-03 11:19:55.277 D/WifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4353, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]
12-03 11:19:55.277 D/UntrustedWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4353, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]
12-03 11:19:55.277 D/OemPaidWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4353, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]
12-03 11:19:55.277 D/MultiInternetWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4353, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]
12-03 11:19:55.277 D/WM-WorkConstraintsTrack(21556): NetworkRequestConstraintController onCapabilitiesChanged callback
12-03 11:19:55.277 D/WM-WorkConstraintsTrack(21556): NetworkRequestConstraintController onBlockedStatusChanged callback false
12-03 11:19:55.277 D/WM-WorkConstraintsTrack(21556): NetworkRequestConstraintController send initial capabilities
12-03 11:19:55.278 D/WM-WorkConstraintsTrack(21556): NetworkRequestConstraintController send initial capabilities
12-03 11:19:55.278 D/WM-WorkConstraintsTrack(21556): NetworkRequestConstraintController send initial capabilities
12-03 11:19:55.278 D/WM-WorkConstraintsTrack(21556): NetworkRequestConstraintController send initial capabilities
12-03 11:19:55.278 D/WM-WorkConstraintsTrack(21556): NetworkRequestConstraintController send initial capabilities
12-03 11:19:55.279 D/WM-WorkConstraintsTrack(21556): NetworkRequestConstraintController send initial capabilities
12-03 11:19:55.279 D/WM-WorkConstraintsTrack(21556): NetworkRequestConstraintController send initial capabilities
12-03 11:19:55.279 D/WM-WorkConstraintsTrack(21556): NetworkRequestConstraintController send initial capabilities
12-03 11:19:55.280 D/WM-WorkConstraintsTrack(21556): NetworkRequestConstraintController send initial capabilities
12-03 11:19:55.280 D/WM-WorkConstraintsTrack(21556): NetworkRequestConstraintController send initial capabilities
12-03 11:19:55.348 I/ReactNativeJS(19651): [2026-12-03T05:49:55.348Z] [INFO] App initialized
12-03 11:19:55.411 D/nativeloader(21676): InitLlndkLibrariesProduct: libEGL.so:libGLESv1_CM.so:libGLESv2.so:libGLESv3.so:libRS.so:libandroid_net.so:libapexsupport.so:libavf.so:libbinder_ndk.so:libc.so:libcamera_metadata.so:libcgrouprc.so:libclang_rt.asan-aarch64-android.so:libclang_rt.hwasan-aarch64-android.so:libcom.android.tethering.connectivity_native.so:libdl.so:libft2.so:liblog.so:libm.so:libmediandk.so:libnativewindow.so:libneuralnetworks.so:libnpumanager.so:libselinux.so:libsync.so:libvendorsupport.so:libvndksupport.so:libvulkan.so:libwrapfd.so
12-03 11:19:55.963 W/chromium(21676): [WARNING:android_webview/browser/network_service/net_helpers.cc:137] HTTP Cache size is: 20971520
12-03 11:19:55.983 I/cext    (21676): Network Time not valid, clear cache.
12-03 11:19:56.132 E/chromium(21676): [ERROR:services/network/network_context.cc:3584] Invalid QUIC hint host: 
12-03 11:19:56.132 E/chromium(21676): [ERROR:services/network/network_context.cc:3584] Invalid QUIC hint host: 
12-03 11:19:56.132 E/chromium(21676): [ERROR:services/network/network_context.cc:3584] Invalid QUIC hint host: 
12-03 11:19:56.132 E/chromium(21676): [ERROR:services/network/network_context.cc:3584] Invalid QUIC hint host: 
12-03 11:19:56.132 E/chromium(21676): [ERROR:services/network/network_context.cc:3584] Invalid QUIC hint host: 
12-03 11:19:56.132 E/chromium(21676): [ERROR:services/network/network_context.cc:3584] Invalid QUIC hint host: 
12-03 11:19:56.237 I/bzlf    (21676): SBN: start network request
12-03 11:19:56.344 I/HttpEngBuilderWrap(21676): NetworkQualityEstimator is unsupported when HttpEngineNativeProvider is used
12-03 11:19:56.398 D/ConnectivityService(  601): requestNetwork for uid/pid:10163/21676 activeRequest: null callbackRequest: 4354 [NetworkRequest [ REQUEST id=4355, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]] callback flags: 0 order: 2147483647 isUidTracked: false declaredMethods: AVAIL|LOST|NC|LP
12-03 11:19:56.401 D/WifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4355, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]
12-03 11:19:56.410 D/UntrustedWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4355, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]
12-03 11:19:56.410 D/OemPaidWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4355, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]
12-03 11:19:56.410 D/MultiInternetWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4355, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10163 RequestorUid: 10163 RequestorPkg: com.google.android.googlequicksearchbox UnderlyingNetworks: Null] ]
12-03 11:19:56.709 I/cexw    (21676): (REDACTED) Updating network time, deviceStartupTimeFromNetworkTime: %s, deviceStartupTimeFromClock: %s
12-03 11:20:00.400 I/AdbWifiNetworkMonitor(  601): Wi-Fi network available
12-03 11:20:00.400 I/AdbWifiNetworkMonitor(  601): Received the same Wi-Fi SSID. Ignoring.
12-03 11:20:00.420 D/WM-WorkConstraintsTrack(21556): NetworkRequestConstraintController onCapabilitiesChanged callback
12-03 11:20:00.426 I/NullBinder( 1172): NullBinder for android.net.action.RECOMMEND_NETWORKS triggering remote TransactionTooLargeException due to Service without Chimera impl, calling uid: 1000, calling pid: 0
12-03 11:20:00.920 I/NearbySharing( 1172): Network state changed: NetworkState(isRestricted=false, isOnline=true, isCongested=false, isMetered=false, isWifiConnected=true)
12-03 11:20:01.271 I/NetworkScheduler.Stats( 1172): (REDACTED) Task %s/%s started execution. cause:%s exec_start_elapsed_seconds: %s
12-03 11:20:03.420 I/AdbWifiNetworkMonitor(  601): Wi-Fi network available
12-03 11:20:03.421 I/AdbWifiNetworkMonitor(  601): Received the same Wi-Fi SSID. Ignoring.
12-03 11:20:03.440 D/WM-WorkConstraintsTrack(21556): NetworkRequestConstraintController onCapabilitiesChanged callback
12-03 11:20:03.449 I/NullBinder( 1172): NullBinder for android.net.action.RECOMMEND_NETWORKS triggering remote TransactionTooLargeException due to Service without Chimera impl, calling uid: 1000, calling pid: 0
12-03 11:20:03.947 I/NearbySharing( 1172): Network state changed: NetworkState(isRestricted=false, isOnline=true, isCongested=false, isMetered=false, isWifiConnected=true)
12-03 11:20:06.433 I/AdbWifiNetworkMonitor(  601): Wi-Fi network available
12-03 11:20:06.433 I/AdbWifiNetworkMonitor(  601): Received the same Wi-Fi SSID. Ignoring.
12-03 11:20:06.437 I/NullBinder( 1172): NullBinder for android.net.action.RECOMMEND_NETWORKS triggering remote TransactionTooLargeException due to Service without Chimera impl, calling uid: 1000, calling pid: 0
12-03 11:20:06.946 I/NearbySharing( 1172): Network state changed: NetworkState(isRestricted=false, isOnline=true, isCongested=false, isMetered=false, isWifiConnected=true)
12-03 11:20:08.783 I/NetworkScheduler.Stats( 1172): (REDACTED) Task %s/%s started execution. cause:%s exec_start_elapsed_seconds: %s
12-03 11:20:08.794 I/NetworkScheduler.Stats( 1172): (REDACTED) Task %s/%s finished executing. cause:%s result: %s elapsed_millis: %s uptime_millis: %s exec_start_elapsed_seconds: %s
12-03 11:20:08.915 D/ConnectivityService(  601): requestNetwork for uid/pid:10176/1526 activeRequest: null callbackRequest: 4360 [NetworkRequest [ REQUEST id=4361, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10176 RequestorUid: 10176 RequestorPkg: com.google.android.apps.photos UnderlyingNetworks: Null] ]] callback flags: 0 order: 2147483647 isUidTracked: false declaredMethods: AVAIL|LOST|NC|BLK
12-03 11:20:08.917 D/WifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4361, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10176 RequestorUid: 10176 RequestorPkg: com.google.android.apps.photos UnderlyingNetworks: Null] ]
12-03 11:20:08.921 D/UntrustedWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4361, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10176 RequestorUid: 10176 RequestorPkg: com.google.android.apps.photos UnderlyingNetworks: Null] ]
12-03 11:20:08.922 D/OemPaidWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4361, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10176 RequestorUid: 10176 RequestorPkg: com.google.android.apps.photos UnderlyingNetworks: Null] ]
12-03 11:20:08.924 D/MultiInternetWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4361, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10176 RequestorUid: 10176 RequestorPkg: com.google.android.apps.photos UnderlyingNetworks: Null] ]
12-03 11:20:09.022 D/WM-WorkConstraintsTrack( 1324): NetworkRequestConstraintController register shared callback
12-03 11:20:09.027 D/ConnectivityService(  601): requestNetwork for uid/pid:10151/1324 activeRequest: null callbackRequest: 4362 [NetworkRequest [ REQUEST id=4363, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10151 RequestorUid: 10151 RequestorPkg: com.google.android.dialer UnderlyingNetworks: Null] ]] callback flags: 0 order: 2147483647 isUidTracked: false declaredMethods: AVAIL|LOST|NC|BLK
12-03 11:20:09.030 D/WM-WorkConstraintsTrack( 1324): NetworkRequestConstraintController onCapabilitiesChanged callback
12-03 11:20:09.031 D/WM-WorkConstraintsTrack( 1324): NetworkRequestConstraintController onBlockedStatusChanged callback true
12-03 11:20:09.032 D/WifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4363, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10151 RequestorUid: 10151 RequestorPkg: com.google.android.dialer UnderlyingNetworks: Null] ]
12-03 11:20:09.032 D/WM-WorkConstraintsTrack( 1324): NetworkRequestConstraintController send initial capabilities
12-03 11:20:09.032 D/UntrustedWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4363, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10151 RequestorUid: 10151 RequestorPkg: com.google.android.dialer UnderlyingNetworks: Null] ]
12-03 11:20:09.032 D/WM-WorkConstraintsTrack( 1324): NetworkRequestConstraintController send initial capabilities
12-03 11:20:09.033 D/WM-WorkConstraintsTrack( 1324): NetworkRequestConstraintController send initial capabilities
12-03 11:20:09.033 D/OemPaidWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4363, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10151 RequestorUid: 10151 RequestorPkg: com.google.android.dialer UnderlyingNetworks: Null] ]
12-03 11:20:09.034 D/WM-WorkConstraintsTrack( 1324): NetworkRequestConstraintController send initial capabilities
12-03 11:20:09.034 D/MultiInternetWifiNetworkFactory(  601): got request NetworkRequest [ REQUEST id=4363, [ Capabilities: INTERNET&NOT_RESTRICTED&TRUSTED&NOT_VCN_MANAGED&NOT_BANDWIDTH_CONSTRAINED Uid: 10151 RequestorUid: 10151 RequestorPkg: com.google.android.dialer UnderlyingNetworks: Null] ]
12-03 11:20:09.070 I/NetworkScheduler.Stats( 1172): (REDACTED) Task %s/%s started execution. cause:%s exec_start_elapsed_seconds: %s
12-03 11:20:09.151 I/NetworkScheduler.Stats( 1172): (REDACTED) Task %s/%s finished executing. cause:%s result: %s elapsed_millis: %s uptime_millis: %s exec_start_elapsed_seconds: %s
12-03 11:20:09.241 I/NetworkScheduler.Stats( 1172): (REDACTED) Task %s/%s finished executing. cause:%s result: %s elapsed_millis: %s uptime_millis: %s exec_start_elapsed_seconds: %s
12-03 11:20:09.459 D/ConnectivityService(  601): Returning BLOCKED NetworkInfo to uid=10176
12-03 11:20:09.484 I/NetworkScheduler.Stats( 1172): (REDACTED) Task %s/%s started execution. cause:%s exec_start_elapsed_seconds: %s
12-03 11:20:09.484 I/NetworkScheduler.Stats( 1172): (REDACTED) Task %s/%s started execution. cause:%s exec_start_elapsed_seconds: %s
12-03 11:20:09.496 I/NetworkScheduler.Stats( 1172): (REDACTED) Task %s/%s finished executing. cause:%s result: %s elapsed_millis: %s uptime_millis: %s exec_start_elapsed_seconds: %s
12-03 11:20:09.551 I/NetworkScheduler.Stats( 1172): (REDACTED) Task %s/%s finished executing. cause:%s result: %s elapsed_millis: %s uptime_millis: %s exec_start_elapsed_seconds: %s
12-03 11:20:10.465 I/GmsThreadNetwork( 1172): [ThreadNetworkModuleInitIntentOperation] phenotype flags updated [CONTEXT service_id=305 ]
12-03 11:20:10.465 I/GmsThreadNetwork( 1172): (REDACTED) [ThreadNetworkModuleInitIntentOperation] Enable component %s
12-03 11:20:10.466 I/GmsThreadNetwork( 1172): (REDACTED) [BorderRouterSynchronizer] Scheduled periodic Border Router sync task: %s
12-03 11:20:10.466 W/GmsThreadNetwork( 1172): [ThreadNetworkModuleInitIntentOperation] Skip joining preferred or random network: flag disabled [CONTEXT service_id=305 ]
12-03 11:20:13.987 D/WM-WorkConstraintsTrack( 1324): NetworkRequestConstraintController onBlockedStatusChanged callback true
12-03 11:20:15.451 I/AdbWifiNetworkMonitor(  601): Wi-Fi network available
12-03 11:20:15.451 I/AdbWifiNetworkMonitor(  601): Received the same Wi-Fi SSID. Ignoring.
12-03 11:20:15.468 D/WM-WorkConstraintsTrack( 1324): NetworkRequestConstraintController onCapabilitiesChanged callback
12-03 11:20:15.476 I/NullBinder( 1172): NullBinder for android.net.action.RECOMMEND_NETWORKS triggering remote TransactionTooLargeException due to Service without Chimera impl, calling uid: 1000, calling pid: 0
12-03 11:20:15.972 I/NearbySharing( 1172): Network state changed: NetworkState(isRestricted=false, isOnline=true, isCongested=false, isMetered=false, isWifiConnected=true)
12-03 11:20:18.461 I/AdbWifiNetworkMonitor(  601): Wi-Fi network available
12-03 11:20:18.461 I/AdbWifiNetworkMonitor(  601): Received the same Wi-Fi SSID. Ignoring.
12-03 11:20:18.468 D/WM-WorkConstraintsTrack( 1324): NetworkRequestConstraintController onCapabilitiesChanged callback
12-03 11:20:18.475 I/NullBinder( 1172): NullBinder for android.net.action.RECOMMEND_NETWORKS triggering remote TransactionTooLargeException due to Service without Chimera impl, calling uid: 1000, calling pid: 0
12-03 11:20:18.970 I/NearbySharing( 1172): Network state changed: NetworkState(isRestricted=false, isOnline=true, isCongested=false, isMetered=false, isWifiConnected=true)
