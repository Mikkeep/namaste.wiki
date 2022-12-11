## Information of different vulnerabilities.

### OWASP top 10 mobile vulnerabilities and common ground with our application:

```
1. Improper Platform Usage:

    Storing orders in global accessible local file
    Tools such as Drozer can access Android intents without proper authorization
```
```
2.  Insecure Data Storage:

    Orders being placed within the app, along the Credit Card numbers
    Possible vulnerability within the local downloaded PDF for Terms & Services, when file has been tampered
```

```
3. Insecure Communication:

    No TLS verification, leads to potential MiTM attack
```

```
4. Insecure Authentication:

    SQL injection when logging in to the application
    Also in a way, the hard coded credentials within the source code
```

```
5. Insufficient Cryptography:

    Flask uses weak key for secret key, used to sign cookies:
        current key: dev
    Can be used for exploiting API endpoints
```

```
6. Insecure Authorization:

    Insecure authorization includes possibility to tamper the user actor id from the client requests
```

```
7. Poor Code Quality:

    No checks for authenticating any resources.
```

```
8. Code Tampering:

    Root & Emulator detection evasion using Frida
    User could redirect the calls to back-end to another server using MiTM or BurpSuite proxy
```

```
9. Reverse Engineering:

    Hard coded credentials, vulnerable to reverse engineering attempts.
```

```
10. Extraneous Functionality:

    Exposure of back-end methods and vulnerabilities
    User inspects how the back-end communicates with the client and tries to deduct some weak-points from this
    Since communication is important with back-end on the app, some of the logic can be deducted based on front-end.
```

### Setting up tools

#### Frida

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

#### dex2jar

Download the jar file from releases:

https://github.com/pxb1988/dex2jar/releases

Instructions of running the application are listed on the repository:
https://github.com/pxb1988/dex2jar

****

#### JD-GUI

Download the release from:

https://github.com/java-decompiler/jd-gui/releases

Instructions on how to run the de compiler are on the Github page:
https://github.com/java-decompiler/jd-gui

****

#### apktool

On Linux apktool can be installed with:

```shell
apt install apktool
``` 
For instructions how to install the tool on other systems follow:
https://ibotpeaches.github.io/Apktool/install/

#### Drozer

#### MiTM

### Vulnerability walk-through

#### SQL Injection

#### Insecure data storage

#### 