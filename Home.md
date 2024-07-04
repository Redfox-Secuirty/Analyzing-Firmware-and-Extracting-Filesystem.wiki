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

Using the binwalk tool, we can extract additional data from the firmware image file.

Binwalk is a versatile tool for identifying well-known file signatures within a given file. While its primary function is to analyse file structures, it can also be utilized in areas like Steganography. For instance, it can uncover hidden files within images.

In the context of router analysis, Binwalk proves invaluable for extracting the filesystem, allowing for deeper inspection and potential modification.

`$ binwalk -e FW_WRT1900ACSV2_2.0.3.201002_prod.img –run-as=root`

![image](https://github.com/Redfox-Secuirty/Analyzing-Firmware-and-Extracting-Filesystem/assets/173128884/88675d9b-83f9-462a-ad21-c2ae155f9e0f)

The above command output also gives basic information about the firmware and filesystem, such as image size, OS, CPU, product name, and compression type.
The filesystem is JFFS2 in little-endian format.

Analysing the extracted file, found two files one is a jffs2 filesystem, and another one looks like a compressed file.

![image](https://github.com/Redfox-Secuirty/Analyzing-Firmware-and-Extracting-Filesystem/assets/173128884/27f39b5b-7111-4397-a79d-f2d065c1933e)

Analysing the compressed file 6870 using strings to find more information about this file.

`$ strings 6870`

![image](https://github.com/Redfox-Secuirty/Analyzing-Firmware-and-Extracting-Filesystem/assets/173128884/0d1b180b-2d89-406e-b86a-13d7c4e32825)

From the above command, it didn’t give much information about the file.

Extracting the content of 6870 file using binwalk.

`$ binwalk -e 6870 –run-as=root`

![image](https://github.com/Redfox-Secuirty/Analyzing-Firmware-and-Extracting-Filesystem/assets/173128884/04f308a4-bc31-4994-b42f-884e3d149b86)

From the above output, we can assume that this is an updated file of the firmware for version 3.10.39.

Analysing the extracted 6870 files, we found that they don’t contain much informational data on it, except 799E38.cpio file which might contain interesting information.

![image](https://github.com/Redfox-Secuirty/Analyzing-Firmware-and-Extracting-Filesystem/assets/173128884/de3d2748-f7d3-4719-afa4-a7008caa03da)

Analysing 799E38.cpio file using strings command.

Cpio stands for "copy in, copy out". It is used for processing archive files such as *.cpio or *.tar and can transfer files in both directions from or into them. Additionally, this command allows accessing archived folders by copying files directly.

`$ strings 799E38.cpio`

![image](https://github.com/Redfox-Secuirty/Analyzing-Firmware-and-Extracting-Filesystem/assets/173128884/3fe1dd94-4b63-4849-907d-66c84e6ef416)

Analysing 600000.jffs2 file and examining its content.

Using file command to analyse file type.

`$ file 600000.jffs2`

![image](https://github.com/Redfox-Secuirty/Analyzing-Firmware-and-Extracting-Filesystem/assets/173128884/0c896569-5a39-41dd-a784-942d513fe50f)

From the above output, it shows the filesystem is jffs2 in little endian format.

Journalling Flash File System version 2 or JFFS2 is a log-structured file system for use with flash memory devices.

Mounting the JFFS2 filesystem.

1. Create the block device.

`$ mknod /dev/mtdblock0 b 31 0`

2. Create a directory for the JFFS2 filesystem in /mnt directory.

`$ mkdir /mnt/jffs2_file`

3. Load the required kernel modules. These modules provide the necessary functionality to interact with JFFS2 filesystems and memory technology devices.

`$ modprobe jffs2`
`$ modprobe mtdram`
`$ modprobe mtdblock`

4. Write the image to /dev/mtdblock0 using dd too.

`$ dd if=600000.jffs2 of=/dev/mtdblock0`

5. Mount the filesystem to /mnt/jffs2_file

`$ mount -f jffs2 /dev/mtdblock0 /mnt/jffs2_file`

6. Jump into the mounted filesystem.

`$ cd /mnt/jfffs2_file`

This command sequence facilitates the extraction and mounting of a JFFS2 filesystem from a router firmware image. 

1. It initializes a block device mtdblock for accessing flash memory.

2. Set up a directory to mount the JFFS2 filesystem.

3. Necessary kernel modules (jffs2, mtdram, mtdblock) are loaded to enable interaction with the JFFS2 filesystem.

4. The firmware image is written onto the block size.

5. The JFFS2 filesystem is mounted onto the designated directory.

![image](https://github.com/Redfox-Secuirty/Analyzing-Firmware-and-Extracting-Filesystem/assets/173128884/91744562-0589-4b01-8ef4-b3e308836d9e)

![image](https://github.com/Redfox-Secuirty/Analyzing-Firmware-and-Extracting-Filesystem/assets/173128884/3fad0cba-d087-4fec-82ca-b209ab6a54c7)

**Step 3: File System Analysis**

Moving to /mnt/jffs2_file, we can list our mounted file.

![image](https://github.com/Redfox-Secuirty/Analyzing-Firmware-and-Extracting-Filesystem/assets/173128884/a4c81d9d-9d83-42be-83e5-423ecbfc78ca)

Analysing the bin folder, found out it is using busy box. In this firmware, most of the binary is linked to a busy box; looking for other binaries, we can assume that it must be using services like SQLite3, smb, and http.

**What is busy box?**

Busy box combines tiny versions of many common UNIX utilities into a single small executable.

![image](https://github.com/Redfox-Secuirty/Analyzing-Firmware-and-Extracting-Filesystem/assets/173128884/895f0dd1-0628-4097-b307-cab0f5b523fd)

**Step 4: Static Analysis**

Examine etc folder for configuration files.

![image](https://github.com/Redfox-Secuirty/Analyzing-Firmware-and-Extracting-Filesystem/assets/173128884/4befa01d-1243-46dd-bc57-d387c5e8e62f)

Analysing the etc folder, we can find many interesting configuration files related to the router. Analyzing the system_defaults file contains juicy information and reveals the password for http_admin_password and many others.

`$ cat system_defaults | grep password`

![image](https://github.com/Redfox-Secuirty/Analyzing-Firmware-and-Extracting-Filesystem/assets/173128884/7f3de7c0-6aad-43ec-963c-1d61ba6979ed)

We can analyse all configuration files to find more information about the product. Some of them which store interesting information about the product are buildate, version, dropbear_rsa_host_key.

### **TL;DR**

Analyzing firmware and extracting filesystems is a critical process in understanding and securing embedded systems. Through this examination, we've uncovered potential vulnerabilities, identified misconfigurations, and gained insight into the underlying architecture and operations of the device. By systematically dissecting the firmware, we can implement robust security measures, ensure compliance with best practices, and enhance the overall resilience of the system. This comprehensive approach not only fortifies the current security posture but also paves the way for ongoing improvements and proactive threat mitigation in the evolving landscape of cybersecurity.

[Redfox Security](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. If you are looking to improve your organization’s security posture, [contact us](https://redfoxsec.com/contact-us/) today to discuss your security testing needs. Our team of security professionals can help you [identify vulnerabilities and weaknesses in your systems and provide recommendations to remediate them](https://redfoxsec.com/services/).

Join us on our journey of growth and development by signing up for our comprehensive [courses](https://academy.redfoxsec.com/).
