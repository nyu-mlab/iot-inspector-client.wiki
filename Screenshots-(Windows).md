# Installing IoT Inspector

(The instructions below apply to both Windows 10 and 11.)

Download our [the source code](https://github.com/nyu-mlab/iot-inspector-client/archive/refs/tags/v3.0.10.zip).

Save the ZIP file anywhere. Right click on the ZIP file. Select **Extract All**. 

<img alt="image" src="https://github.com/user-attachments/assets/6b9fd85d-d804-4a88-ae65-c2079fa0f8fa" />

---

Open the extracted folder. Click the **IoT Inspector** shortcut, highlighted in red.

<img alt="image" src="https://github.com/user-attachments/assets/a2408f10-84c1-42f6-9e1a-20e3ea6b62ec" />

--- 

After clicking it, you will see the dialog box below. Select **Yes** to run the PowerShell script.

<img alt="image" src="https://github.com/user-attachments/assets/056c8e36-4038-4aa9-8713-c6775143da76" />

---

Assuming you don't have Npcap installed (the screenshot indicates whether you have it), IoT Inspector will install it for you, as it is a runtime dependency. If you do NOT have it, click I agree: ????

<img alt="image" src="https://github.com/user-attachments/assets/456987d9-8f01-4579-9908-336ad722ee8f" />

---

Click **I agree**.

<img alt="image" src="https://github.com/user-attachments/assets/98882d18-f348-4a52-90e9-aff21481d09d" />

---

Click Next. Please don't change the selected boxes.

<img alt="image" src="https://github.com/user-attachments/assets/ad40d63a-15d9-4a28-8af0-5cfa11724d7f" />

Once the Driver has finished installing, click Next:

<img alt="image" src="https://github.com/user-attachments/assets/852508e2-2868-4979-bea9-eb3db24423bf" />

Click Finish to conclude installing NPcap.

<img alt="image" src="https://github.com/user-attachments/assets/24d81247-dd81-4b9f-b55b-fa9639306daa" />

Please note that installing UV is done automatically; however, once the installation is complete, close the terminal and create a new one. As shown in the screenshot, press enter, then type exit, or click the X
<img alt="image" src="https://github.com/user-attachments/assets/01c7def6-94ab-45be-91d7-1e9e87f8f1f7" />

Click the IoT Inspector shortcut on your Desktop again, and allow PowerShell to run again. As everything is installed, you should see a screen where the Python package is being downloaded. This may take a few minutes, but you only need to do this once. All future runs are much faster:

<img alt="image" src="https://github.com/user-attachments/assets/fe46d06e-207b-4d9b-8f91-0e6a41c9dd05" />

Click Allow for Python to run.

<img alt="image" src="https://github.com/user-attachments/assets/c6245c91-ac1f-4312-9774-bb9d75918a2c" />

You're now free to use IoT Inspector!

# Running IoT Inspector
First, you need to provide your Prolific ID and click `Submit ID`

<img alt="image" src="https://github.com/user-attachments/assets/f1069bbe-22e5-41bf-b784-698995a324c6" />

During the first run of IoT Inspector, a warning screen appears. If you accept the risks of a slowed network, confirm that you own your network or have permission from the network's owner, and then click OK.

<img alt="image" src="https://github.com/user-attachments/assets/7a291b42-1b86-4dc4-946a-87cea76e60a5" />

## Device List
Under the Device List, you can view the list of all detected IoT devices on your network. **I'd like to point out that IoT Inspector uses a default interface; therefore, if the devices are connected wirelessly, you should use only a wireless connection. ** 

In Device List, you can see:
* IP Address
* MAC Address
* OUI Vendor
* Device ID API output

Note: When running IoT Inspector for the first time, you will typically see this screen. Please don't take any action; the UI will automatically refresh. **Also, the devices may appear as Unnamed Device, please give it 15 seconds for a name to appear too**

Once some devices are found, you can see what your Laptop has discovered. As shown in the screenshot, you can see bar graphs for uploads and downloads. **Note: sometimes the UI is a bit slow, THIS IS EXPECTED as it attempts to load a new graph every second.**

<img alt="image" src="https://github.com/user-attachments/assets/427f7ec7-b951-44d3-ab7d-804728781790" />

In our example, imagine you want to label packets with the name 'Amazon Technologies'. This is likely an Amazon IoT device. Click it, and it will take you to the Detailed Device view.

Note, there are three buttons (Highlighted in Green):
* Inspected, if selected (red), you are actively collecting network traffic of the device.
* Favorite, the device is on a "Favorite" list and shows on the bottom left of the screen first
* Blocked, explicitly avoid collecting network data of the device

<img alt="image" src="https://github.com/user-attachments/assets/be92b5f5-b0fd-48a1-9810-ab8df225ecf4" />

## Device Details (Overview)
The Device Detail page first shows a much larger upload and download bar graph plotting the amount of network bits sent/received in the last 60 seconds, shown here:

<img alt="image" src="https://github.com/user-attachments/assets/96e09ca7-fcc9-42d0-b9b9-e1e91023a54c" />

Furthermore, if you scroll further down, you can see a table showing the hosts that communicate with your device for both upload and download traffic.

<img alt="image" src="https://github.com/user-attachments/assets/ac1ea75e-e5d9-40bb-b048-bebbe1392cc8" />

## Device Details (Packet Labeling)

First, scroll all the way to the top and click the `Label` button.

<img alt="image" src="https://github.com/user-attachments/assets/9d19e568-4333-4310-b71f-0dd0b42d83cd" />

Once you click `Label`, you will see three new menu options. Click the arrows to select the correct device type, device, and label. When working with Amazon Echo, select `Smart Speaker` as the device type and choose the correct Amazon Echo. Then select the activity you will be recording. **When you are content with the labels, click the Start Button.**

<img alt="image" src="https://github.com/user-attachments/assets/6712af37-f21e-47c6-8796-d523adb53768" />

<img alt="image" src="https://github.com/user-attachments/assets/57516820-bc34-45e2-b759-621fcb829300" />

You will eventually see both a countdown and a `Labeling Complete` button become available to you. **When you are done completing the task, e.g., when Amazon Echo finishes reading the latest news headline, immediately click the Labeling Complete button.**

<img alt="image" src="https://github.com/user-attachments/assets/1de3ac24-0f35-4144-8f20-2257e1f63d9a" />

<img alt="image" src="https://github.com/user-attachments/assets/47840e71-0370-4f1f-9af9-f526dd8e1fbf" />

When you click `Labeling Complete`, it may take the UI a bit to return to its default state. You should wait a bit. If you try to label immediately, you may see a message stating to wait, as shown here:

<img alt="image" src="https://github.com/user-attachments/assets/eae688cd-2aee-4cbe-ab7e-afd2c75b175d" />

Once the packets are delivered, you will see a message something like the following:

<img alt="image" src="https://github.com/user-attachments/assets/9ee76277-b338-4663-be12-cc848539609e" />

Please continue the Labeling process with different labels until you complete your task.

## Overall Statistics
This is the overall statistics page

<img alt="image" src="https://github.com/user-attachments/assets/bc9e28d6-079f-48f3-bd97-0c5913d1cb88" />

## Settings
Nothing is set here, just yet

<img alt="image" src="https://github.com/user-attachments/assets/8f8e0f4a-8845-457a-b115-80526a6d7c70" />

# Closing IoT Inspector

As IoT Inspector relies on PowerShell, you need to close the terminal by clicking the `X` and then close all IoT Inspector browser windows.

<img alt="image" src="https://github.com/user-attachments/assets/9c147cbc-a8de-4bc8-914a-3256b946afd7" />
