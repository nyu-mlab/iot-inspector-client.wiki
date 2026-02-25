# Installing IoT Inspector

(The instructions below apply to both Windows 10 and 11.)

**Before running, please confirm that your computer is connected to Wi-Fi and NOT via a direct cable connection to the Internet.**

Download our [the source code](https://github.com/nyu-mlab/iot-inspector-client/archive/refs/tags/v3.0.13.zip).

Save the ZIP file anywhere. Right-click on the ZIP file. Select **Extract All**. 

<img alt="image" src="https://github.com/user-attachments/assets/6b9fd85d-d804-4a88-ae65-c2079fa0f8fa" />

---

Open the extracted folder. **Double-click the IoT Inspector shortcut, highlighted in red.**

<img alt="image" src="https://github.com/user-attachments/assets/a2408f10-84c1-42f6-9e1a-20e3ea6b62ec" />

--- 
Click the **Open** Button

<img alt="image" src="https://github.com/user-attachments/assets/f14c4d10-3da3-42f5-b4a6-39abb7e24a60" />

---

After clicking it, you will see the dialog box below. Click **Yes** to run the PowerShell script.

<img alt="image" src="https://github.com/user-attachments/assets/056c8e36-4038-4aa9-8713-c6775143da76" />

---

If you see a pop-up to install NPcap, click **I agree**.

<img alt="image" src="https://github.com/user-attachments/assets/98882d18-f348-4a52-90e9-aff21481d09d" />

---

Click Next. Please **DO NOT** change the selected boxes.

<img alt="image" src="https://github.com/user-attachments/assets/ad40d63a-15d9-4a28-8af0-5cfa11724d7f" />

---

Once the Driver has finished installing, **Click Next**:

<img alt="image" src="https://github.com/user-attachments/assets/852508e2-2868-4979-bea9-eb3db24423bf" />

---

Click Finish to conclude installing NPcap.

<img alt="image" src="https://github.com/user-attachments/assets/24d81247-dd81-4b9f-b55b-fa9639306daa" />

---

Once the installation is complete, **click the X to close the terminal**

<img alt="image" src="https://github.com/user-attachments/assets/01c7def6-94ab-45be-91d7-1e9e87f8f1f7" />

---

**Double-click the IoT Inspector shortcut again**. 

<img alt="image" src="https://github.com/user-attachments/assets/a2408f10-84c1-42f6-9e1a-20e3ea6b62ec" />

---

You should see this screen. Wait a few minutes.

<img alt="image" src="https://github.com/user-attachments/assets/fe46d06e-207b-4d9b-8f91-0e6a41c9dd05" />

---

**Click Allow** and IoT Inspector should automatically launch in a new browser window.

<img alt="image" src="https://github.com/user-attachments/assets/c6245c91-ac1f-4312-9774-bb9d75918a2c" />

---

# Running IoT Inspector

If IoT Inspector crashes, or if you want to reset and rerun it, simply close all existing browser and terminal windows that mention IoT Inspector, and **double-click the IoT Inspector icon**.

**Before running, please confirm that your computer is connected to Wi-Fi and NOT via a direct cable connection to the Internet.** 

<img alt="image" src="https://github.com/user-attachments/assets/a2408f10-84c1-42f6-9e1a-20e3ea6b62ec" />

---

First, you need to provide your Prolific ID and click `Submit ID`

<img alt="image" src="https://github.com/user-attachments/assets/f1069bbe-22e5-41bf-b784-698995a324c6" />

---

During the first run of IoT Inspector, a warning screen appears. **Click the `OK, I understand and wish to proceed` button**

<img alt="image" src="https://github.com/user-attachments/assets/9c78a1d7-3a58-43f0-a502-fb2059550edf" />

## Device List
Under the Device List, you can view all detected IoT devices on your network.

Note: When running IoT Inspector for the first time, you will typically see this screen. Please don't do anything; the UI will automatically refresh. Also, the devices may appear as Unnamed Device. Please give it about 2 seconds for the names to be populated.

<img alt="image" src="https://github.com/user-attachments/assets/72549a72-cdde-4e01-8115-3d9da5b9e1ec" />

---

**Double-click the link of a device called Amazon Technologies**, as this is your Amazon Echo. If you have multiple Amazon Echos, you will see duplicate entries for `Amazon Technologies`. You can find the IP Address from the [Alexa app](https://www.amazonforum.com/s/question/0D54P00007PgUuJSAV/how-do-i-find-the-ip-address-for-my-amazon-echo), and match the IP Address with your Echo and the specific device's IP Address.

<img alt="image" src="https://github.com/user-attachments/assets/2996b17e-c8db-4306-9fa4-7b47fceee2c7" />

## Device Details (Packet Labeling)

**Double-click the `Label` button**.

<img alt="image" src="https://github.com/user-attachments/assets/8ebd16db-a49c-4a6d-9c3d-23847a9d9cab" />

---

You will see three new menu options. **Click the arrows to select the correct device type, device, and label**. When working with Amazon Echo, select `Smart Speaker` as the device type and choose the correct Amazon Echo. You can refer [here](https://www.amazonforum.com/s/question/0D54P00007PgUuJSAV/how-do-i-find-the-ip-address-for-my-amazon-echo) to help confirm the IP Address/Mac Address is in fact your Amazon Echo.

Once you are sure that this is the device, click `Yes, Confirm`.

**Note: If you wrongly select the device, you might not be eligible for payment**.

<img alt="image" src="https://github.com/user-attachments/assets/9fd8ad7b-a5cc-46cf-b97a-ea789687341f" />

---

If there is a mismatch, IoT Inspector will notify you. **If you indeed made a mistake, please click the `Fix it: Clear old Identity` button.

<img  alt="image" src="https://github.com/user-attachments/assets/8863a53b-36c4-4288-abad-752b566c993d" />

---
When you are ready, click the **Start** Button.

<img alt="image" src="https://github.com/user-attachments/assets/285dfc4e-1e0e-493f-a9f5-83890cffc161" />

You will eventually see a pop-up prompting you to prepare to start your activity.

<img alt="image" src="https://github.com/user-attachments/assets/aa6761ed-618d-447f-9942-5f4b9d5a519a" />

---

Two Buttons become available:

- If you feel you made a mistake on your label, click the `Cancel current labeling session`, and you will restart the labeling process and drop all collected packets.

- See the Google Survey, it will tell you when to click the `Label Complete`. You can track elapsed time using the pop-up; this will be useful for the idle-time-counting task, which you only need to do once.

<img alt="image" src="https://github.com/user-attachments/assets/e1608d61-b52e-49ae-ae19-37d8b579c346" />

---

When you click `Labeling Complete`, it may take the UI a bit to return to its default state. If you try to label immediately, you may see a message asking you to wait, as shown here: "Please wait before starting your next task."

<img alt="image" src="https://github.com/user-attachments/assets/954865b6-a54b-4bcc-8ef0-c8d4508e580e" />

---

Once the packets are delivered, you will see a message like the following. **Please repeat the Labeling process with different labels until you have completed your task.** This table tells you how many labels you have achieved so far, too. Please ensure you complete 1 label for each specific task for your Amazon Echo.

<img alt="image" src="https://github.com/user-attachments/assets/30b1b1d9-ece1-447d-adaa-f8510c3f58d4" />

---

**Ideally, when you have fully completed your task, your table should look like the following**. Note: the Device could be an Amazon Echo Show, an Amazon Echo Spot, or an Amazon Echo - Other.

Device | Activity Label | Labels Complete
---|---|---|
Amazon Echo Show | Use a voice command to ask for time | 5
Amazon Echo Show | Use a voice command to increase volume | 5
Amazon Echo Show | Use a voice command to ask for the current weather today | 5
Amazon Echo Show | Use a voice command to ask for the latest news headlines | 5
Amazon Echo Show | Idle Time: No Activity, just background traffic for 600 seconds | 1

Alternatively, this is what it should look like in IoT Inspector UI
<img alt="final_screen" src="https://github.com/user-attachments/assets/9fe0d821-6bd5-4f29-9a13-a3fdd249cf56" />

---

# Closing IoT Inspector

On IoT Inspector, go to Settings, and you will see an `Exit Application` button; click it to close IoT Inspector, and close the browser.

<img alt="image" src="https://github.com/user-attachments/assets/94e107ee-5abb-4c82-aa22-6ead8f629cae" />

---

# Submitting Logs and Collecting Payment

Do **NOT** forget to complete the [Google Survey](https://docs.google.com/forms/d/1Aj4PsQRr1hBUckMLSLYPUUNf5KqFGgpZYIFZ9T49k18). Please submit the config.json and inspector.log files from the folder where IoT Inspector is installed.

<img alt="image" src="https://github.com/user-attachments/assets/66955f94-7b3c-4d6d-8958-243617a4ba8b" />

# Potential Issues
1. If you see an error about certificates, delete your IoT Inspector folder, restart your computer, and pick up where you left off.

2. If Alexa, when you start issuing commands, seems to disconnect from the Internet, e.g., it would say something like "I'm sorry I can't help with that" or something along those lines. If this occurs, please message us on Prolific.

3. Please avoid downloading IoT Inspector into a folder that is being backed up by OneDrive. It is unlikely to cause issues, but still recommended.

