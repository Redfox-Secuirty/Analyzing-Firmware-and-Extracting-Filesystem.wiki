Firmware is an embedded piece of software used in hardware devices to control their functionality, typically stored in nonvolatile memory and designed to provide specific instructions to allow for certain tasks to be accomplished by specific hardware devices.

# **Firmware Analysis**

Firmware analysis provides several advantages, including vulnerabilities like sensitive data exposures and preventing device compromise or data tampering. It enhances security by detecting malicious activities and offers insights into firmware operation. Additionally, it enables simulated pen testing without physical devices, facilitating cost-effective security assessments. Overall, firmware analysis plays a vital role in strengthening the security of devices and systems, safeguarding them against potential threats.

**Steps:**

Extracting and analysing firmware filesystems involves several steps to understand the internal components and functionalities of a device's firmware. 
Here is a summary of the process:

**1. Firmware Acquisition:**

i. Obtain the firmware image from the device or manufacturer’s website.

ii. Ensure the firmware is legitimate and untampered.

**2. Firmware Extraction:**

**i. Identify the File System:** Use tools to determine the type of filesystem used in the firmware (e.g., JFFS2, YAFFS, SquashFS).

**ii. Extract the Filesystem:** Utilize extraction tools (e.g., binwalk, dd, 7-Zip) to unpack the firmware image and access the file system.

**3. File System Analysis:**

**i. Mount the File System:** Mount the extracted filesystem on a Linux environment for easier exploration.

**ii. Explore Directory Structure:** Navigate through the directories to understand the layout and contents of the firmware.

**iii. Identify Key Files:** Look for important files such as configuration files, executables, scripts, and libraries.

**4. Static Analysis:**

**i. Examine Configuration Files:** Review configuration files for hardcoded credentials, network settings, and other sensitive information.

**ii. Analyze Executables:** Use reverse engineering tools (e.g., Ghidra, IDA Pro, radare2) to analyze binaries and understand their behaviour.

**iii. Check for Vulnerabilities:** Look for known vulnerabilities in software components and outdated libraries.

**5. Dynamic Analysis:**

**i. Emulate the Firmware:** Use emulation tools (e.g., QEMU) to run the firmware in a controlled environment.

**ii. Monitor Behavior:** Observe the firmware’s behaviour, network activity, and interactions with other systems.

**6. Report Findings:**

**i. Document Vulnerabilities:** Create detailed reports on any security vulnerabilities or weaknesses discovered.

**ii. Provide Recommendations:** Suggest mitigation strategies and improvements to enhance the security of the firmware.

By following these steps from Step 1 to Step 4, you can extract and analyse firmware filesystems to detect potential security breaches on devices and bolster their overall security posture.

**Step 1: Firmware Acquisition**

For analysis of the firmware, I am using [FW_WRT1900ACSV2_2.0.3.201002_prod ](https://github.com/prokunal/Dumping-Router-Firmware-Image)image.
Clone the repository and extract all files using 7z linux built-in tool.

$ git clone https://github.com/prokunal/Dumping-Router-Firmware-Image

Extracting the firmware image from the archive.

`$ 7z x FW_WRT1900ACSV2_2.0.3.201002_prod.zip`

Step 2: Firmware Extraction

Analysing the firmware using the file command.

`$ file FW_WRT1900ACSV2_2.0.3.201002_prod.img`

The above command provides basic details about the firmware image, such as legacy mode, firmware architecture, product name, compression type, creation date and entry point.

![image](https://github.com/Redfox-Secuirty/Analyzing-Firmware-and-Extracting-Filesystem/assets/173128884/e8b950d5-bdb9-4030-92d0-308a4b23a9e5)

Using strings command to analyse the image.

`$ strings FW_WRT1900ACSV2_2.0.3.201002_prod.img`

From the above command, we can analyse the strings to find more details about the firmware.

![image](https://github.com/Redfox-Secuirty/Analyzing-Firmware-and-Extracting-Filesystem/assets/173128884/8fe36ede-1ce1-4de3-930c-21b73c42c799)

