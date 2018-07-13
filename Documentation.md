# Documentation

***
* To **run programme** you need to use _Python3.6_. Like this:  
`$ python3.6 cryptocube.py`
***
* To _**encrypt**_ your message you have to do these steps:
1. Enter a _encrypting_ mode by `[E/D/Q]>>e` 
2. Then, type your message
3. Type filename that you want
4. The program will encrypt your message and put two files (**.ccm** and **.cck**) in the directory whose name you specified earlier

***
* To **_decrypt_** your message you have to do these steps:
1. Enter a decrypting mode by `[E/D/Q]>>d`
2. Then, type yours **.ccm** and **.cck** full filenames (relative to the current directory)
3. The program decrypts the message and displays the result

***
* To **quit program** type `[E/D/Q]>>q`

***
## Developer _mode/settings_
* To enter the **developer console** you can type this cmd:  
`[E/D/Q]>>dev`
* And then you will see this:  
`CC-Dev-console>>`
* To exit dev-console type `q`
### Here are the settings and actions that you can perform in this console:  
1. **Multiple rotation** function. This setting changes the encryption and decryption algorithm. When it is **turned off**, all message cubes are rotated by one set of commands (key). **When enabled**, each cube rotates by an individual set of commands, and the key at the output will be much longer. At this point, enabling this setting will break the encryption.  
`CC-Dev-console>>mr on` will turn on the setting  
`CC-Dev-console>>mr off` will turn off.

