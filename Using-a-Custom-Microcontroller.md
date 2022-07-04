Although the Myo Armband can be used seamlessly with the MyoHMI Application, chances are that some users may not find the Armband suitable to their needs. Perhaps you find the Armband to be low-performing, expensive, or simply hard to find especially after it has been discontinued. This page will help users connect their own Myo device to the MyoHMI app, so that anyone can explore the benefits of MyoHMI.

## Table of Contents  
[Prerequisites](#Prerequisites)  
[Uploading to an Arduino device](#uploading-to-your-android-device)  
[Connecting to the Myo Device](#connecting-to-the-myo-device)  
[Using the Application](#using-the-application)  
* [EMG Tab](#emg-tab)  
* [Features Tab](#features-tab)  
* [Classification Tab](#classification-tab) 

[Reset and Validation Testing  ](#reset-and-validation-testing)

## Prerequisites
You will need the following:
* A microcontroller with an Analog-to-Digital Converter. Most microcontrollers such as the [Arduino Uno](https://store-usa.arduino.cc/products/arduino-uno-rev3) should have this.
* If your microcontroller does not have it built-in already, a Bluetooth-Low-Energy (BLE) module such as the [HM-10](https://www.amazon.com/DSD-TECH-Bluetooth-iBeacon-Arduino/dp/B06WGZB2N4).
* An IDE such as [Arduino](https://www.arduino.cc/en/software) installed on your computer.

## Uploading to your Android device

1. Make sure that your [Android device is in developer mode](https://developer.android.com/studio/debug/dev-options)

2. [download this repository](https://github.com/alexanderadavid/Myo-HMI-Android/archive/master.zip) and unzip.

    or, via the command line (you will need git):

    `git clone https://github.com/alexanderadavid/Myo-HMI-Android`

3. Open Android Studio. Then, click file>open and navigate to your unzipped MyoHMI_Android folder

4. Once the project is open in Android Studio it will prompt you to "Install Missing SDK's" or "Setup SDK's". Click 'Install'.

5. We need to manually install another SDK. Go Tools > SDK Manager > Check "Android 7.0 Nougat" API Level 24 > Click "Ok" to download the additional SDK.

6. You will now be prompted to sync Gradle. If you are prompted to sync Gradle files, click "Sync Now". If you are not prompted, do it manually by File > "Sync Project with Gradle Files"

7. You are now ready to upload to your device! Make sure your Android device is connected to your computer. Click the green play button at the top of Android Studio. Then, select your device under "Connected Devices" and click "OK".

After a few moments, the app should be open on your device.

## Connecting to the Myo Device

To connect the Myo Device with your application, tap the <img src="https://image.flaticon.com/icons/png/128/61/61140.png" alt="" width="20" height="20"> in the top right corner of the app: 

Then tap "Connect to Myo"

<p align="center">
  <img src="https://i.imgur.com/hngjrBb.png" width = "340">
</p>

On the next screen, click "Scan". If using the Myo Armband, make sure that it is awake by waving it around. You must also enter the number of EMG channels that you are using. After a few seconds your device should show up under "Devices Detected", tap it.

<p align="center">
  <img width="250" alt="image" src="https://user-images.githubusercontent.com/52586334/176348453-17883445-1e5f-4a37-9756-c837dade13ed.png">
</p>

You will be taken back to the "EMG" tab.

## Using the Application

Now its time to train the app to recognize your hand gestures.

### EMG Tab

The EMG tab can be used to display the raw data coming in from the connected EMG device. You can also change which channels are being displayed using the drop-down menu next to the plotter. If you wish to pause the stream, you can tap the <img src="https://i.imgur.com/UHXL1vi.png" alt="" width="40" height="30"> in the bottom right corner.

<p align="center">
  <img src="https://user-images.githubusercontent.com/52586334/176569559-3e5739f0-244a-4c7d-8298-cc289f4e7acd.gif" width = "340">
</p>

Up to 4 EMG data streams can be viewed simultaneously.

### EMG Armband Tab

If you are using a Myo Armband, the "EMG Armband" tab may provide a better experience than the generic EMG tab. You can visualize the raw data stream from each of the 8 sensors on the armband by tapping the different colored rectangles.

<p align="center">
  <img src="https://i.imgur.com/iLOxeWy.gif" width = "340">
</p>

You can also vibrate the armband by tapping the icon in the bottom right.

### Features Tab

Next, go to the "Features" tab. You can select which time domain features you would like to extract from the raw signal, to be sent to train the machine learning model. You can also select which of the Myo's IMU sensors you would like to use.

<p align="center">
  <img src="https://i.imgur.com/YQ8qnJb.gif" width = "340">
</p>

### Classification Tab

The last tab, the Classification Tab, is used to select the machine learning algorithm and gestures to be trained. If you want to add a gesture, type it in the "Add Gesture" box then hit the '+'. You can delete any selected gestures by tapping the trash icon. When you have selected all of the gestures you would like to train, hit the "Train" button. The app will count down then prompt you to hold each gesture.

<p align="center">
  <img src="https://i.imgur.com/O445DaW.gif" width = "340">
</p>

After the training phase, you will see a gesture output. You've just trained the app to recognize your hand gestures!!!

## Reset and Validation Testing

After training is complete you can tap the back arrow next to "Live" to reset. You can also help out the developer by running a cross validation test. To do this tap the cloud upload button, you will go through the training phase again. After this second training phase, hit "Cloud" to upload your testing data to the servers.

<p align="center">
  <img src="https://i.imgur.com/n5Ly9HC.png" width = "340">
</p>
