## Estimates for different vulnerabilities completion

### SQL injection

Login field is not properly sanitized.
Easy vulnerability. ``` 5-30min ```

### Frida

Requires research on how the tool works and how it is installed on a device.
After installation, the application needs to be inspected to be able to craft the exploit.
The exploit needs to be made after inspection. Overall can take time to gather information of the steps.
``` 2-3 hours ```

### APK decompile and recompile

Relatively straightforward process. Installation of tools takes some time and getting to know how they work.
If using the VS Code plugin APKLab, this process could be very fast. ``` 1-2h ```

### APK reversing

Decompile the apk file back to Java source code. Process is not hard. Tools are installed quickly. ``` 1h ```
In addition the time of looking through the code and gaining understanding of the application takes time.

This is combined with the admin panel, with the hard coded password. And how detection's work during application start up. ``` 1h ```

### In secure storage

Noticing that the device saves the orders to a text file and fetches the order records according to what is the user's id on the file. Based on intelligence on the source code. ``` 1h ``` 

### Flask cookie decode

Flask uses weak secret key to encrypt the cookie for signing the session id. This cookie could be either brute-forced really quickly, since ``` dev ``` is not that secure key. Or just some wordlist attack. Ready made tools are available. Allows one to use admin API calls. ``` 1h ``` 

### Man in the middle

Setting up software and configuring Android is straight forward. ``` 1h ```