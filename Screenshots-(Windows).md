# Installing IoT Inspector

(The instructions below apply to both Windows 10 and 11.)

Download our [executable](https://github.com/nyu-mlab/iot-inspector-client/releases/download/Inspector2-win-x64/IoT-Inspector-Package.zip).

The executable can install IoT Inspector anywhere; in this case, it is on the Desktop:

<img width="1892" height="917" alt="image" src="https://github.com/user-attachments/assets/9ac2a218-e8f8-4b12-96bc-dbc28b8e6e51" />

Click the IoT Inspector Installer, you will see a screen pop up, click Yes:

<img width="1914" height="921" alt="image" src="https://github.com/user-attachments/assets/65dd9618-4ceb-4323-87e9-330beed64ce7" />

You will see the install page. Click Next:

<img width="1911" height="874" alt="image" src="https://github.com/user-attachments/assets/eefa1095-316f-4fdd-a7d1-a0684d4069dd" />

Click "Install," and do not change the installation path.

<img width="1909" height="878" alt="image" src="https://github.com/user-attachments/assets/19fc304d-d58e-485f-bca7-724ab5fcf061" />

Click Next again:

<img width="1899" height="925" alt="image" src="https://github.com/user-attachments/assets/9ad561bb-6deb-4956-b447-9579e7f26678" />

Click Finish: 
<img width="1918" height="928" alt="image" src="https://github.com/user-attachments/assets/125b5448-edf9-4e81-ae4a-93add7d1901b" />

**You completed the first step of placing the files, but did not install it**\

Once the Installer finishes, you should see a shortcut on your Desktop, highlighted in red, and click it.

<img width="1912" height="921" alt="image" src="https://github.com/user-attachments/assets/6bf3680a-4e34-499a-9590-e297d7bea697" />

Select Yes, the batch script calls PowerShell scripts that do the installation and run IoT Inspector

<img width="1907" height="933" alt="image" src="https://github.com/user-attachments/assets/1036f10c-f188-4ae6-b803-b6f98b91d0de" />

Assuming you don't have Npcap installed (the screenshot indicates whether you have it), IoT Inspector will install it for you, as it is a runtime dependency. If you do NOT have it, click I agree:

<img width="1912" height="1036" alt="image" src="https://github.com/user-attachments/assets/1291ed85-6b8e-4885-88bf-3b89b6917f5c" />

<img width="1910" height="923" alt="image" src="https://github.com/user-attachments/assets/072c6e12-0f41-4dae-bd21-341d2dc69f19" />

Click Next. Do not change the selected boxes.

<img width="1918" height="933" alt="image" src="https://github.com/user-attachments/assets/2fc4f4a7-47cb-4c89-b2c1-16e3b9b7e8fa" />

Once the Driver has finished installing, click Next:

<img width="1918" height="933" alt="image" src="https://github.com/user-attachments/assets/952c9640-3b02-4e57-a06c-1ce43e5e2eaa" />

Click Finish to conclude installing NPcap

<img width="1914" height="923" alt="image" src="https://github.com/user-attachments/assets/b74997a9-1ee4-45c7-9776-cc7d48f52cbe" />

Installing UV is done automatically; however, once installation is complete, CLOSE the terminal and create a new one. As shown in the screenshot, press enter then type exit, or just click the X
<img width="1918" height="928" alt="image" src="https://github.com/user-attachments/assets/1cfa0957-aa8c-46d5-b245-7f2c6b6e88f8" />

Click the IoT Inspector shortcut on your Desktop again, and allow PowerShell to run again, as everything is installed, you should see a screen where the python package is being downloaded. This may take a few minutes; however, you only need to do this once. All future runs are much faster:

<img width="1905" height="887" alt="image" src="https://github.com/user-attachments/assets/fe46d06e-207b-4d9b-8f91-0e6a41c9dd05" />

Click Allow for Python to run

<img width="1914" height="925" alt="image" src="https://github.com/user-attachments/assets/c6245c91-ac1f-4312-9774-bb9d75918a2c" />

You're now free to use IoT Inspector!

# Running IoT Inspector

During the first run of IoT Inspector, a warning screen appears. If you accept the risks of a slowed network, confirm that you own your network or have permission from the network's owner, and then click OK.

<img width="1901" height="842" alt="image" src="https://github.com/user-attachments/assets/d1e139ab-b448-4875-a003-72a10e0003ae" />

## Device List
Under the device list, you can see the list of all detected IoT devices from your network. **It is important to note, as of now, IoT Inspector uses a default interface, so if the devices are connected wirelessly, you should be using ONLY a wireless connection.**. 

In Device List, you can see:
* IP Address
* MAC Address
* OUI Vendor
* Device ID API output

It also showed an upload and download bar graph of traffic over the last 60 seconds for all devices actively receiving traffic.

<img width="1641" height="830" alt="image" src="https://github.com/user-attachments/assets/a65d5361-78af-4915-ab01-943ab4ce25e5" />

Note, there are three buttons:

* Inspected, if selected (red), you are actively collecting this data
* Favorite, the device is on a "Favorite" list and shows on the bottom left of the screen first
* Blocked, explicitly avoid collecting network data of the device

## Overall Statistics
This is the overall statistics page

<img width="1893" height="923" alt="image" src="https://github.com/user-attachments/assets/a210b614-5f7b-4e84-bd9b-5b15c64723ac" />

## Device Details (Packet Labeling)
This is similar, but when you click for a specific device, you also collect a table of recent network traffic, as shown here, for both upload and download

<img width="1814" height="875" alt="image" src="https://github.com/user-attachments/assets/d8cf45ea-8e4b-4140-9015-f42fd900e1d5" />

<img width="1799" height="764" alt="image" src="https://github.com/user-attachments/assets/feaf8143-447f-4d33-bed0-c8c9622e304f" />


If you want to label packets, first provide your Prolific ID and click 'Continue'. Please read the terms carefully, as providing your ID implies consent to collect the packages for the specific device being monitored. 

<img width="1485" height="407" alt="image" src="https://github.com/user-attachments/assets/0cf1a96c-40d7-46e3-834a-8752838fbf62" />

Once you provide your prolific ID, a Label Button should appear; click it.

<img width="1495" height="584" alt="image" src="https://github.com/user-attachments/assets/f85a3681-174f-4bf8-b89e-882ffd553131" />

First, select the device category, which filters the device to label and the activity. Once the labels are correct, click Start. You will see a 5-second countdown to prepare to do the activity.

<img width="1535" height="573" alt="image" src="https://github.com/user-attachments/assets/82957556-293e-4ffe-87c7-41f5a648cbcd" />

When you see **Labeling in Progress**, all packets with the source or destination of the selected MAC address are being collected. When you are done, click *Labeling Complete*

<img width="1501" height="655" alt="image" src="https://github.com/user-attachments/assets/ba3b8b7f-4f3c-4362-b2ae-81e5c67269b3" />

You should see a green message stating Success, and click Label Complete. Repeat the labeling again!
<img width="1787" height="864" alt="image" src="https://github.com/user-attachments/assets/ec984a73-6fc7-428d-a364-76dc2f07a707" />

## Settings
Nothing is set here, just yet

<img width="1900" height="920" alt="image" src="https://github.com/user-attachments/assets/03fd0252-78c7-4109-9295-26b1937a5091" />

# Closing IoT Inspector

As IoT Inspector relies on PowerShell, click Enter, close all localhost tabs, and close the admin terminal.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/77c8a9c1-6a6f-4143-be79-af602b75b005" />


