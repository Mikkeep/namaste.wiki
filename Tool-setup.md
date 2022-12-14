# Setting up tools


## AVD creation in Android Studio

```
If you don't know how to create an android virtual device, here is a simple tutorial to create an avd that we used in this project.

1. First you should open this project with Android Studio. Then you should open the device manager that is located on the right side of the Android Studio window. 

2. Now you should see a list of virtual devices if there are any. If you want to create one you need to press create a device button in the device manager.

2. Then you need to select the phone. Choose Pixel 3a XL. Notice to choose version without Google play store.

3. After choosing the phone and pressing next you should choose the release. Choose release named "R" which has "API level of 30", and runs "Android 11.0".

4. After this you click next and you are in summary window. You can change the name if you want to. 

5. Then click finish and you have a new Android virtual device. You probably need to download these used images so prepare to have 10+ GB on your device. 
```

****

## Frida

Frida requires rooted device for easy functionality. Our test included emulator from Genymotion, which was rooted already. Instructions for rooting are in Frida's quick start Android page:

https://frida.re/docs/android/

[Github repository of Frida](https://github.com/frida/frida)
Steps to install Frida can be found from there as well.

Requirements install:

```shell
pip install frida-tools
pip install frida
npm install frida
``` 

If command
```shell
frida --version
```
works, everything should be working.
**** 
<b> IF PROBLEMS WITH VERSIONS ARISE:

Usage of same Android SDK and Android Debug Bridge (adb) is important to ensure proper functionality when connecting to the Android device later on. Our testing produced problems with Genymotion emulator, as it used it's own SDK. From Genymotion settings the default adb tool could be set to the same binary Android Studio uses. This way there are no compatibility issues between versions.

At least Android Studio comes with adb tools ready for use. If these tools do not match the version of the computer, following steps can change the used package to same as studio:

```shell
adb kill-server
sudo cp ~/Android/Sdk/platform-tools/adb /usr/bin/adb
sudo chmod +x /usr/bin/adb
adb start-server
```
****

Download the correct version of Frida server from [frida-releases](https://github.com/frida/frida/releases)

For Frida version 16.0.7 we used frida-server-16.0.7-android-x86.xz
Extract the file and preferably change the name of the binary to something easier, such as frida-server

```shell
unxz frida-server-16.0.7-android-x86.xz
mv frida-server-16.0.7-android-x86.xz frida-server
```

Push the frida-server binary to the Android device using adb (Device has to be online and running).
List of devices using adb:
```shell
adb devices -l
``` 
Push the file to the mobile device with: ```adb push frida-server /data/local/tmp ```. The command places the server binary to path ```/data/local/tmp``` where it will be run later for the Frida to work.

Change the file permissions:
```shell
adb shell chmod 777 /data/local/tmp/frida-server
```
Then start the Frida server with commands:
```shell
adb shell
cd /data/local/tmp/
./frida-server
``` 
Now the Frida server is running on the Android device and frida-tools can be used from the computer to connect to the device by debug instance.
NOTE:
Frida server has to be restarted between boots of the emulator/device.

****

## dex2jar

Download the jar file from releases:

https://github.com/pxb1988/dex2jar/releases

Instructions of running the application are listed on the repository:
https://github.com/pxb1988/dex2jar

****

## JD-GUI

Download the release from:

https://github.com/java-decompiler/jd-gui/releases

Instructions on how to run the de compiler are on the Github page:
https://github.com/java-decompiler/jd-gui

****

## apktool

On Linux apktool can be installed with:

```shell
apt install apktool
``` 
For instructions how to install the tool on other systems follow:
https://ibotpeaches.github.io/Apktool/install/

## jadx

Download the latest release from Github:
https://github.com/skylot/jadx/releases

And unzip the folder to wanted location.
Use jadx script inside /bin folder in the extracted directory.

## uber-apk-signer

Download the latest release from Github:
https://github.com/patrickfav/uber-apk-signer/releases

Use the java file with:

```shell
java -jar uber-apk-signer.jar --apks /path/to/apks
``` 

## Drozer

****

## MiTM

In this project we managed to demonstrate MiTM with the use of mitmproxy. Mitmproxy is a free and open source interactive HTTPS proxy. In this project all traffic can be monitored when tls is not enabled but when enabled mitm is much harder to demonstrate and we can only monitor order-requests.  

First you should have mitmproxy installed. We are using also more tips from mitmproxy's docs.
Install mitmproxy from here: https://mitmproxy.org

### WITHOUT TLS

On this demonstration you should start the backend server manually. There are instructions for server start without Docker here: https://github.com/Mikkeep/namaste/wiki/Backend#environment-setup-without-docker

First we should start mitmproxy-server. We can use mitmproxy's mitmweb-command that opens up a web-client where you can see the traffic coming from the given address.

```shell
$ mitmweb
```

This opens the client and we are now listening traffic from 127.0.0.1:8080

Run the emulator from the android studio as external. Link for instructions: https://developer.android.com/studio/run/emulator-commandline
We start the emulator via terminal so we can also set the http-proxy to same address as the listening address.

You can check your android devices with the following command:
```shell
$ ./emulator -list-avds
```
This should list your devices.

When you have selected your device use the following command to start it. Switch @Pixel_3a_API_30_arm64-v8a with your device @{device}. I suggest that you use the same device and you can create it in Android Studio.

```shell
$ cd /Users/{user}/Library/Android/sdk/emulator
$ ./emulator @Pixel_3a_API_30_arm64-v8a -http-proxy 127.0.0.1:8080
```

Now when we start using our app in the emulator we can see the traffic between the server and app.

### WITH TLS

DISCLAIMER: PREPARE TO GOOGLE UP AND HAVE POTENTIAL ISSUES

With tls enabled you should start the server with Docker and the instructions are found here: https://github.com/Mikkeep/namaste/wiki/Backend#docker-usage

Now this is a bit tricky. First we need to install mitm certificate to our android-device. We need to start our mitmproxy server with ssl-insecure option:

```shell
$ mitmweb --ssl-insecure
```
Then we need to be very precise to follow these instructions so we can install mitm-cert to the device. The best way is to follow the instructions in the link: https://docs.mitmproxy.org/stable/howto-install-system-trusted-ca-android/

When this is done we can start our device. Remember to start the device with writable-system option.
```shell
$ cd /Users/{user}/Library/Android/sdk/emulator
$ ./emulator @Pixel_3a_API_30_arm64-v8a -writable-system
```

Now we can start the app in the device and after login and only after login you can put the proxy back on the device.
You press the "three dots" on the right side of emulator window. Then you go to settings-->proxy. There we put manual proxy configuration and add hostname as 127.0.0.1 and port as 8080. After this you should see traffic on the mitmweb-client when you add orders. If you try to do something else on the app when the proxy is on. The app probably freezes so you need to put it back off to use the app normally.

This demonstration was quite troublesome so if you manage to get the whole app to work with proxy and tls on, I salute you.

**** 