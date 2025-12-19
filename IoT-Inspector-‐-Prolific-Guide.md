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

If IoT Inspector crashes, or if you want to reset and run it again, simply close all existing browser and terminal windows that mention IoT Inspector, and **double-click the IoT Inspector icon**.

**Before running, please confirm that your computer is connected to Wi-Fi and NOT via a direct cable connection to the Internet.** 

<img alt="image" src="https://github.com/user-attachments/assets/a2408f10-84c1-42f6-9e1a-20e3ea6b62ec" />

---

First, you need to provide your Prolific ID and click `Submit ID`

<img alt="image" src="https://github.com/user-attachments/assets/f1069bbe-22e5-41bf-b784-698995a324c6" />

---

During the first run of IoT Inspector, a warning screen appears. **Click the `OK, I understand and wish to proceed` button**

<img alt="image" src="https://github.com/user-attachments/assets/7a291b42-1b86-4dc4-946a-87cea76e60a5" />

## Device List
Under the Device List, you can view the list of all detected IoT devices on your network.

Note: When running IoT Inspector for the first time, you will typically see this screen. Please don't do anything; the UI will automatically refresh. **Also, the devices may appear as Unnamed Device, please give it about 2 seconds for the names to be populated**.

<img alt="image" src="https://github.com/user-attachments/assets/427f7ec7-b951-44d3-ab7d-804728781790" />

---

**Double-click the link of a device called Amazon Technologies**, as this is your Amazon Echo. If you have multiple Amazon Echos, you will see duplicates of `Amazon Technologies`. You can find the IP Address from the [Alexa app](https://www.amazonforum.com/s/question/0D54P00007PgUuJSAV/how-do-i-find-the-ip-address-for-my-amazon-echo), and match the IP Address with your Echo and the specific device's IP Address.

<img alt="image" src="https://github.com/user-attachments/assets/2996b17e-c8db-4306-9fa4-7b47fceee2c7" />

## Device Details (Packet Labeling)

**Double-click the `Label` button**.

<img  alt="image" src="https://github.com/user-attachments/assets/d15f8b08-fa88-4d2e-83f2-284c188dfb12" />

---

You will see three new menu options. **Click the arrows to select the correct device type, device, and label**. When working with Amazon Echo, select `Smart Speaker` as the device type and choose the correct Amazon Echo. Then select the activity you will be recording. **When you are OK with the labels, click the `Start` Button.**

<img alt="image" src="https://github.com/user-attachments/assets/123eea75-7c02-46d5-a476-eeda2bcd55f3" />

---

**When you are done completing the task, e.g., after you finish waiting for two minutes without interacting with your Amazon. Click the `Labeling Complete` button.** The GUI shows the label selected and time elapsed since you pressed `Start`.

<img alt="image" src="https://github.com/user-attachments/assets/8ec12d82-5376-4c7d-99d0-bb819b85211b" />

---

When you click `Labeling Complete`, it may take the UI a bit to return to its default state. If you try to label immediately, you may see a message stating to wait, as shown here:

<img alt="image" src="https://github.com/user-attachments/assets/eae688cd-2aee-4cbe-ab7e-afd2c75b175d" />

---

Once the packets are delivered, you will see a message like the following. **Please repeat the Labeling process with different labels until you have completed your task.** This table tells you how many labels you have completed so far, too. Please ensure you complete 1 label for each specific task for your Amazon Echo.

<img alt="image" src="https://github.com/user-attachments/assets/ba3c20aa-a27a-4fb5-aa69-8be227b7bb9d" />


---

# Closing IoT Inspector

On IoT Inspector, go to Settings, and you will see an `Exit Application` button; click it to close IoT Inspector, and close the browser.

<img alt="image" src="https://github.com/user-attachments/assets/fcbf9f8e-6796-4456-81c8-ddd367e05020" />

<img alt="image" src="https://github.com/user-attachments/assets/e664857a-e0d3-4538-963e-aaef3e5184f6" />

---

# Submitting Logs and Collecting Payment

Do NOT forget to complete the [Google Survey](https://docs.google.com/forms/d/1Aj4PsQRr1hBUckMLSLYPUUNf5KqFGgpZYIFZ9T49k18). You need to submit the config.json and inspector.log files; they can be found in the folder where IoT Inspector is located.

<img alt="image" src="https://github.com/user-attachments/assets/66955f94-7b3c-4d6d-8958-243617a4ba8b" />




