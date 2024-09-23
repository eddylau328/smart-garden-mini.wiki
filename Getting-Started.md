# Getting Started

# Tasks for setup the Environment

- [ ] Setup the Arduino environment for writing Arduino codes and compile to Esp32
- [ ] Testing your Esp32 Library can connect and upload program to your esp32
- [ ] Cloning the project from GitLab and setup your Git Environment
- [ ] Setup Visual Studio Code for your code editor and allow accessing some of the Arduino function
- [ ] Import other Arduino Libraries for this project

## Setup Arduino

Download and install the Arduino IDE from the [Arduino Home Page](https://www.arduino.cc/en/software).

Open Arduino IDE, go to **File > Preferences**

![arduino-setup-step2.png](sources/arduino-setup-step2.png)

Enter [`https://dl.espressif.com/dl/package_esp32_index.json`](https://dl.espressif.com/dl/package_esp32_index.json) into the “Additional Board Manager URLs” field as shown in the figure below. Then, click the “OK” button:

![arduino-setup-step3.png](sources/arduino-setup-step3.png)

Open the Boards Manager. Go to **Tools > Board > Boards Manager…**

![arduino-setup-step4.png](sources/arduino-setup-step4.png)

Search for esp32 and press install button for installing the “ESP32 by Espressif Systems“.

![arduino-setup-step5.png](sources/arduino-setup-step5.png)

## Test Esp32 Library

Go to **Tools > Board** and choose ESP32 Dev Module.

![esp32-test-step1.png](sources/esp32-test-step1.png)

Select the suitable Port in Tools. Please make sure you connected the ESP32 first.

![esp32-test-step2.png](sources/esp32-test-step2.png)

Copy the Esp32 LED blink code for testing your ESP32 Library. Make sure you save the Arduino script file after copy the code to Arduino IDE.

```arduino
/*
 * ESP32 LED Blink Example
 * Board ESP23 DEVKIT V1
 *
 * ON Board LED GPIO 2
 */

#define LED 2
#define BlinkPeriod 1000

void setup() {
  // Set pin mode
  pinMode(LED,OUTPUT);
}

void loop() {
  delay(BlinkPeriod);
  digitalWrite(LED,HIGH);
  delay(BlinkPeriod);
  digitalWrite(LED,LOW);
}
```

Press the Upload button in the Arduino IDE. If it success upload to the Esp32, "Done uploading" message should appear on the left side of the window.

![esp32-test-step4.png](sources/esp32-test-step4.png)

You should see your Esp32 start blinking according to the blink period defined in the script. (Noted: not all the Esp32 will have a blue LED, it could be another color)

![esp32-test-result.png](sources/esp32-test-result.png)

## Cloning The Project

Before cloning your project, make sure you install the Git. For more details, please go to the [Git Installation Guide](https://www.notion.so/smart-garden-mini/additional-information/git-installation).

For cloning the project from GitLab, open your Git Bash Window or Terminal Window, and select your desired working directory. After that, you can paste the following command for cloning the project from GitLab.

```bash
git clone https://gitlab.com/eddylau328/smart-garden-mini.git
```

After inputting the command, it may ask you to enter your username and password for GitLab. Just make sure you input the correct information for the authorize process from GitLab. You should have messages which are similar to the code block below.

```bash
$ git clone https://gitlab.com/eddylau328/smart-garden-mini.git
Cloning into 'smart-garden-mini'...
remote: Enumerating objects: 295, done.
remote: Counting objects: 100% (295/295), done.
remote: Compressing objects: 100% (172/172), done.
remote: Total 1171 (delta 143), reused 245 (delta 119), pack-reused 876
Receiving objects: 100% (1171/1171), 545.27 KiB | 1.42 MiB/s, done.
Resolving deltas: 100% (507/507), done.
```

After that, if you try to input some git commands for checking the information of the repository, you will be given a warning message like this.

```bash
$ git branch
fatal: not a git repository (or any of the parent directories): .git
```

As you are not at the project directory, Git cannot find any .git folder that stores the repository details. Therefore, you need to find the corresponding project folder using 'ls' command and access to the directory using 'cd' command.

```bash
$ ls
smart-garden-mini/

$ cd smart-garden-mini/
```

After that, if you call the 'git branch' command, you will receive all the branches created in your **local repository**.

```bash
$ git branch
* master
```

For showing branches in the **remote repository**, you can add the argument 'remote' to 'git branch' command.

```bash
$ git branch --remote
  origin/HEAD -> origin/master
  origin/develop
  origin/eddie-test
  origin/master
  origin/page-collection
  origin/sensor-error-check
```

To set up your local repository for developing, paste the following command for creating a remote-tracking branch for the develop branch and any other branch if you are assigned to work on.

```bash
git checkout -b develop origin/develop
```

```bash
git checkout -b <local-branch-name> <remote-branch-name>
```

As we will not work directly on master and develop branches, make sure you checkout to the branch assigned to you. For example, if I am assigned to the page-collection branch.

```bash
$ git branch
* develop
  master
  page-collection

$ git checkout page-collection
Switched to branch 'page-collection'
Your branch is up to date with 'origin/page-collection'.

$ git branch
  develop
  master
* page-collection      // make sure you are in page-collection branch
```

## Setup VS Code

First thing you need to make sure you have installed the Visual Studio Code. After that, open Extension in the left side of the window.

[https://www.notion.so](https://www.notion.so)

Type 'Arduino' in your search Extension. Select the first one which is 'Arduino for Visual Studio Code' and install it.

[https://www.notion.so](https://www.notion.so)

After that, select **File > Preferences > Settings**.

![vscode-setup-step3.png](sources/vscode-setup-step3.png)

Select Extensions and expand the list, you should able to find 'Arduino configuration'.

![vscode-setup-step4.png](sources/vscode-setup-step4.png)

Scroll down and stop when you find '**Arduino: Path**' setting. Paste the directory of your installed Arduino.exe. In this case, I installed my Arduino in my C:\Program Files (x86)\Arduino

![vscode-setup-step5.png](sources/vscode-setup-step5.png)

After that, select **File > Open Folder...** and select the project you have clone previously.

![vscode-setup-step6.png](sources/vscode-setup-step6.png)

![vscode-setup-step7.png](sources/vscode-setup-step7.png)

Make sure you have checkout to the develop branch, if not, copy the command and paste to your Terminal.

```bash
git checkout develop
```

If you are in the develop branch, you should be able to see two main folders inside smart-garden-mini. Open sg-mini-firmware to see whether it contains sg-mini-firmware.ino file.

![vscode-setup-step8.png](sources/vscode-setup-step8.png)

After that, press ctrl + shift + p to bring up the command palette. Type 'initialize', you should be able to see a selection called 'Arduino: Initialize' even you do not finish the whole word.

![vscode-setup-step9.png](sources/vscode-setup-step9.png)

Select the 'Arduino: Initialize', you would see a list of all the .ino files you can select for compiling. Scroll down the list and found the sg-mini-firmware.ino file.

![vscode-setup-step10.png](sources/vscode-setup-step10.png)

![vscode-setup-step11.png](sources/vscode-setup-step11.png)

After you select this, a folder called '.vscode' should be generated.

![vscode-setup-step12.png](sources/vscode-setup-step12.png)

You can select your board config by selecting the ESP32 Dev Module.

After that, if you open '.vscode' and select the arduino.json, you should see something like this.

![vscode-setup-step14.png](sources/vscode-setup-step14.png)

Then, press `ctrl + shift + p` to bring up the command palette again. This time type 'port' and select 'Arduino: Select Serial Port'. This is action is actually similar to the action you have done in Test Esp32 Library using the Arduino IDE but instead, you are using the VS Code Editor.

![vscode-setup-step15.png](sources/vscode-setup-step15.png)

![vscode-setup-step16.png](sources/vscode-setup-step16.png)

After selecting the port, you have finished setting up your Visual Studio Code for writing Arduino code. In case you want to change any settings, you can simply bring up the command palette, and type the corresponding keywords. For example, if you want to change the board to Arduino UNO, simply type 'board config' and you should able to see a select called '**Arduino: Board Config**'.

## Import Arduino Libraries

Here is the final step you before uploading the sg-mini-firmware.ino to your Esp32:

First, you need to find the Arduino Library folder, it usually located at the Document folder in your user folder. If you have never installed or import any library using the Arduino Library Manager, the folder should be empty.

![import-library-step1.png](sources/import-library-step1.png)

Copy all the libraries folder inside sg-mini-firmware-library and paste all the libraries inside the Arduino Library folder.

![import-library-step2.png](sources/import-library-step2.png)

![import-library-step3.png](sources/import-library-step3.png)

Then go back to your VS Code editor, and open the sg-mini-firmware.ino. You can either do a Verify process or directly upload the code. For my usual case, I will prefer directly call the upload, as the upload will automatically do the verify before uploading.

![import-library-step4.png](sources/import-library-step4.png)

After pressing the upload button, you would see a terminal window appear below in your editor, which says that it is starting to upload the sketch. If no error related to the library dependencies, it should be able to finish the verification process and proceed to the upload process. And if you follow all the steps, you should be able to upload the sg-mini-firmware.ino to your Esp32.

![import-library-step5.png](sources/import-library-step5.png)

![import-library-step6.png](sources/import-library-step6.png)

Congratulation! You have finished all the setup procedures. You can now start to contribute to the project.
