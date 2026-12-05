# EX.NO: 3 – VIRTUALIZATION: INSTALLATION AND CONFIGURATION OF ORACLE VIRTUALBOX & KALI LINUX

## Aim
To install and configure Oracle VirtualBox, install Kali Linux, and execute basic Linux commands in a virtualized environment.

## Objectives
- Understand virtualization technology.
- Install Oracle VirtualBox.
- Create a virtual machine.
- Install Kali Linux.
- Execute basic Linux commands.
- Understand the Linux operating system.

## Software Requirements
- Windows 10 / Windows 11
- Oracle VirtualBox
- Kali Linux ISO Image
- Minimum 8 GB RAM
- Minimum 50 GB free storage space

---

## Part A – Installing Oracle VirtualBox

1. Download Oracle VirtualBox from the official website.
2. Run the downloaded installation file.
3. Click **Next**.
4. Keep the default installation settings.
5. Click **Install**.
6. Restart the computer if required.

**Download:** [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads)

## Part B – Downloading Kali Linux

1. Visit the official Kali Linux download page.
2. Select the 64-bit installer ISO image.
3. Download the ISO image.
4. Wait for the download to complete.

**Download:** [Kali Linux](https://www.kali.org/get-kali/)

## Part C – Creating a Virtual Machine

1. Open Oracle VirtualBox.
2. Click **New** to create a virtual machine.
3. Enter the following configuration:

| Parameter | Value |
|---|---|
| Name | Kali Linux |
| Type | Linux |
| Version | Debian (64-bit) |
| Memory Size | 4096 MB |
| Storage Size | 30 GB |

4. Select the downloaded Kali Linux ISO file.
5. Click **Start** to boot the virtual machine.

## Part D – Installing Kali Linux

1. Select **Graphical Install** from the boot menu.
2. Choose the preferred language.
3. Select the region.
4. Create a username.
5. Set a password.
6. Configure the disk partition.
7. Complete the installation process.
8. Restart the virtual machine.

## Part E – Executing Basic Linux Commands

The following basic Linux commands were executed in the Kali Linux terminal.

### Commands and Their Purpose

| Command | Purpose |
|---|---|
| `pwd` | Display the current directory |
| `ls` | Display files and folders |
| `cd` | Change the directory |
| `mkdir` | Create a new directory |
| `rmdir` | Remove a directory |
| `touch` | Create a file |
| `cp` | Copy a file |
| `mv` | Move a file |
| `rm` | Delete a file |
| `clear` | Clear the terminal screen |
| `date` | Display the current date and time |
| `whoami` | Display the username |

### Example – Execution of Linux Commands

```bash
# Clear the terminal screen
clear

# Display the current directory
pwd

# List files and folders
ls

# Create a new directory
mkdir cloudlab

# Change the directory
cd cloudlab

# Create a new file
touch sample.txt

# Display files
ls

# Copy a file
cp sample.txt copy.txt

# Rename a file
mv copy.txt renamed.txt

# Display files
ls

# Delete files
rm renamed.txt
rm sample.txt

# Go back to the parent directory
cd ..

# Remove the empty directory
rmdir cloudlab

# Display current date and time
date

# Display the current username
whoami
```

### Output

<img width="779" height="325" alt="cloud_security_exp3" src="https://github.com/user-attachments/assets/a0127bb6-f5e2-4cd9-9839-7287ae0a0698" />

### Result

Thus, Oracle VirtualBox was installed and configured successfully. Kali Linux was installed in the virtual machine, and all the basic Linux commands (`pwd`, `ls`, `cd`, `mkdir`, `rmdir`, `touch`, `cp`, `mv`, `rm`, `clear`, `date`, and `whoami`) were executed successfully.





