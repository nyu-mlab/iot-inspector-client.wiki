# Installing IoT Inspector

(The instructions below apply to both Windows 10 and 11.)

Download our precompiled [Zip file](https://github.com/nyu-mlab/iot-inspector-client/releases/download/Inspector2-win-x64/IoT-Inspector-Package.zip).

Extract it to anywhere you like, as shown below:

![Screenshot 2023-08-15 130709](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/5e803c7b-f191-438a-ace2-2a5a93072932)

Extracting the Zip file will take a few minutes, as shown below:

![Screenshot 2023-08-15 130731](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/e88bdc4a-aa18-4baa-884b-510562df233b)

Once the Zip file has been extracted, you will see the contents below. Double-click on the "IoT Inspector" shortcut icon, as shown below. Do not move the "IoT Inspector" shortcut icon elsewhere.

![Screenshot 2023-08-15 131049](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/bf433d06-1518-44bf-82cf-a637554bfdbe)

You will likely see a warning. Click "Open". If you don't trust us, you can inspect the shortcut's properties yourself. You will see that it simply runs a Python script.

![Screenshot 2023-08-15 131117](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/afa55e38-608b-4e2e-bf21-21f20861709d)

Once you run the "IoT Inspector" shortcut, the installation process will start automatically, as shown below. You just sit and wait.

![Screenshot 2023-08-15 131210](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/a563c942-ac12-4013-a24a-247cb0cb4803)

![Screenshot 2023-08-15 131227](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/e6f16367-c062-49ea-accc-955a0e53ae20)

If you are asked to install Npcap, just proceed with the default configurations:

![Screenshot 2023-08-20 at 12 45 18](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/337299b4-e259-4a7c-89e3-b82bc62af897)
![Screenshot 2023-08-20 at 12 45 32](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/4e1a257c-ebfd-47b0-b360-844f12d67dc1)
![Screenshot 2023-08-20 at 12 45 42](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/b94ec353-2097-4a64-9b7a-acc4cab67d81)

The screen below will appear frozen for a few minutes, as we are installing all the necessary Python packages. Be patient.

![Screenshot 2023-08-15 131442](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/3f1e49d1-9dcf-4e76-8533-f1b80783cc9c)

Once installation is successful, a browser window will open, as shown below:

![Screenshot 2023-08-15 133759](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/727150fe-67c8-410b-9c89-3ecb935e388b)

There might be a warning (below). Click "Allow Access".

![Screenshot 2023-08-20 at 12 49 55](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/25939d5c-8743-469e-bd3a-da90a98cc424)

You're now free to use IoT Inspector!

# Running IoT Inspector

Just double-click on the same "IoT Inspector" shortcut icon, and you're good to go. Remember: Do not move the icon to somewhere else. If you'd like to move, move the entire "IoT-Inspector-Package" folder.

![Screenshot 2023-08-15 131049](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/49512621-bc8b-45b3-9f05-02a236851492)

When you run IoT Inspector for the first time, you might see a screen like below -- lots of unknown devices. Just wait for a few minutes as IoT Inspector captures more data from your network:

![Screenshot 2023-08-15 133922](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/cf211f3e-2719-453c-b3c2-f04126e6707f)

For example, this is the screen for my Amazon Echo:

![Screenshot 2023-08-15 134212](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/740c17b1-286e-4013-8605-bbfc68657997)

I can check what countries my Amazon Echo communicates with:

![Screenshot 2023-08-15 134140](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/3f2d6524-26b5-488e-b967-5d3a2493e098)

Below is a list of my devices (some renamed accordingly):

![device list](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/942006ca-ea69-4709-b14d-e862dfb08a10)

What my devices are doing in general:

![overall device activities](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/e6bf3acd-98ce-4997-ae38-4a68a46d29f5)

What domains my devices are communicating with in general:

![overall device activities - domains](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/2827e8d6-cbe4-48c0-b7c8-17d82b4ec4f9)

My iRobot is contacting these locations:

![irobot countries](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/0bb8ee07-e363-4611-b175-b97b66d9de73)

My Amazon Echo is talking to these domains:

![echo - domains](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/410ef11d-d8af-4a91-9761-e0a9e7e19a59)
![echo - domains - table](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/e6fed04b-22da-4c4c-8191-9756ccc255f3)

Settings page:

![settings](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/1e544f6e-426d-4419-b5dd-3340460bd913)



# Closing IoT Inspector

Click the "Quit IoT Inspector" button on the webpage, or simply close this terminal window:

![Screenshot 2023-08-15 134406](https://github.com/nyu-mlab/iot-inspector-client/assets/1479070/b4ae4a14-d6c3-422f-9d60-169914ac9239)

