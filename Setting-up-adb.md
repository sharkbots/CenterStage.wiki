### **Setting adb up on your device**

1. Check if you have adb set up by typing in adb in your Android Studio terminal. If you do, skip to the section "Connecting to the Control Hub via adb connection".
2. Download [Android Studio SDK Platform Tools](https://developer.android.com/studio/releases/platform-tools).
3. Extract the zip file into your Android file on your computer or in any other easily accessible folder. It should be in your root directory's Program Files.

    ![image](https://user-images.githubusercontent.com/106632850/210304598-b6d90e88-7e19-401d-a982-bcd309a3e82b.png)


_The following section only applies to a Windows device. Consult this [website](https://phoenixnap.com/kb/set-environment-variable-mac) to Set Environment Variables on a mac. You can then skip to "Connecting to the Control Hub via adb connection"._

4. Add the full path of your folder to your PATH environment variable: 
    * Copy the full path of your folder from File Explorer  
![image](https://user-images.githubusercontent.com/106632850/210305303-00ebce65-3466-4ada-8a9e-14971dc39841.png)

    * Go to Edit Environment variables for your account
    * Select Path in User variables and click Edit
    * Select New and paste in the path of your folder. It should now pop up in the list within the Path environment variable.
![image](https://user-images.githubusercontent.com/106632850/210306218-ed07d50c-56cf-4d29-87f1-e209325a1e20.png)
    * Do the same in System variables.
5. `adb` should now be setup on your computer. Restart your terminal and type in adb to check.
### **Connecting to the Control Hub via adb connection**
1. Connect to the Control Hub wifi.
2. Connect your computer to the Control Hub with a USB cable
3. Open up your terminal and type `adb kill-server`
4. Then, type in `adb tcpip 5555`. It doesn't matter if it connects to a different server instead of 5555.
5. Unplug the USB cable.
6. Run the command `adb connect 192.168.43.1`
You should now be connected to the Control Hub. This allows you to build the code directly from your Android Studio onto the Control Hub as long as you are connected to the wifi.
