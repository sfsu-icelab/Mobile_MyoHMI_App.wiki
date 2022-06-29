This page covers several topics involving the incorporation of Amazon Web Services to move the pattern recognition portion from the local Android device to the cloud. This is meant for developers and will require use of the command line.

## Table of Contents

[Prerequisites](#prerequisites)  
[Connecting to a Standard Server](#connecting-to-a-standard-server)  
[Amazon Web Services Lambda](#amazon-web-services-lambda)  
[Amazon Web Services EC2](#amazon-web-services-ec2)

## Prerequisites
* An Android device running Android 5.1 (Lollipop) or greater with Bluetooth 4 (Bluetooth Low Energy)
* A [Myo Armband](https://www.myo.com/)
* [Android Studio](https://developer.android.com/studio/index.html) installed on your computer
* [This repository](https://github.com/alexanderadavid/Myo-HMI-Android.git) (Myo-HMI-Android) cloned in your desktop
* For the server portion, you will need Java 8 and Maven installed on the server.

## Connecting to a Standard Server

You can move the pattern recognition to any server by sending the raw Myo data via a TCP connection. Follow these steps to set up the server.
   
You will need to send the HMI_CloudCompute directory to your server.

To do this, open up a terminal window and cd into the cloned project directory. Then, transfer files via scp:

#### From your computer 

(Mac or Linux):
```
cd Myo-HMI-Android
sudo scp -r HMI_CloudCompute <server user>@<server IP adress>:~
```
(Windows):

Windows has no SCP client, you must [use putty](https://it.cornell.edu/managed-servers/transfer-files-using-putty).

Then, open up a second terminal window and login to your server:

(Mac or Linux):
```
sudo ssh <server user>@<server IP adress>
```
(Windows):

Again, [use putty](https://mediatemple.net/community/products/dv/204404604/using-ssh-in-putty-).

##

Now we need to add your server IP address to the Android application. First you need to know the IP address of your server - you can use the `ifconfig` command from your server.

Then add the IP to the Java files ServerCommunicationThread.java and ClientCommunicationThread.java in Android Studio:

in ServerCommunicationThread.java:

```java
public ServerCommunicationThread() {
    this.mServer = <IP Address>;
}
```
and in ClientCommunicationThread.java:

```java
public ClientCommunicationThread() {
    this.mServer = <IP Address>;
}
```

Now, we need to uncomment the line in FeatureCalculator.java (in Android Studio) that sends data to our server:

```java
thread.send(sendWindow);// TCP Connection
```
##
Now Myo data will be routed to your server. The only remaining step is to start the server.

From your server, cd into the HMI_CloudCompute directory, build and run the Maven project

#### From your server window (Linux, Mac, or Windows):
```
cd HMI_CloudCompute  
mvn build  
mvn exec:java -D exec.mainClass=com.ucla.max.DataProducer.DataProducer
```

Your server is running and ready to accept data! As soon as you run the Myo-HMI-Android application, Myo data will be routed to your server and predictions will be sent back..

## Amazon Web Services Lambda

This portion will take you through setting up AWS Lambda to handle the pattern recognition portion of the application. This tutorial assumes you have an AWS account.

If you do not have the AWS command line interface (awscli) installed follow [this tutorial](https://docs.aws.amazon.com/cli/latest/userguide/awscli-install-linux.html).

First, we must deal with permissions by creating an IAM role. Follow [these instructions (only Step 2.2)](https://docs.aws.amazon.com/lambda/latest/dg/with-on-demand-custom-android-example-create-iam-role.html) to create an IAM role for your function.

Then, with your newly created IAM role, [configure your awscli to access your IAM role](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html)

Also from the IAM role, update the pool identity number and region to the credentials.java file in Android Studio:

```java
public static final String COGNITO_POOL_ID = "<region>:<pool identity number>";

public static final String COGNITO_POOL_REGION = "<region>";
```

After adding necessary permissions, you will be able to upload an executable jar file (Lambda function) to your account. Execute the re-upload-lambda.sh shell script from the HMI Lambda directory:

```
cd HMI_Lambda
sh re-upload-lambda.sh
```

The function is now uploaded! If you want to use this Lambda function for pattern recognition, uncomment the following line in featurecalculator.java:

```java
new Lambda.LTask().execute(sendWindow); //Calls Lambda
```

## Amazon Web Services EC2

You can also use AWS EC2 as the server. Assuming you already have an EC2 instance running, the only thing you have to do is setup EC2 to accept incoming data on the proper port:

To do this, go to the running EC2 instance. In the left panel click on "Security Groups" and click on the security group linked to your EC2 instance. In the bottom panel, click on the "inbound" tab then click edit>add rule>Custom TCP
Rule> then ad "9940" to port range, and add "0.0.0.0/0" in the IP address field.

Your EC2 instance is now setup to accept incoming traffic on port 9940 (the set port HMI_CloudCompute).

You can now treat EC2 like a standard server. Proceed with [Connecting to a Standard Server](#connecting-to-a-standard-server) .