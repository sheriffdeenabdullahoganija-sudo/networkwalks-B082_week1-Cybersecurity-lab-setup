# Cybersecurity Lab Environment Setup

## Project Overview

This project involves the setup and configuration of a practical cybersecurity laboratory environment for penetration testing, ethical hacking, and cybersecurity practice.

The lab environment was created using VirtualBox and Kali Linux. A dedicated NAT Network was configured to allow communication between virtual machines within the laboratory environment.

This project follows the practical lab setup requirements provided during the internship.

## Objectives

The main objectives of this project are to:

* Set up a virtual cybersecurity laboratory environment.
* Configure VirtualBox for cybersecurity practice.
* Create and configure a NAT Network.
* Set up a Kali Linux virtual machine.
* Configure the network settings of the Kali Linux VM.
* Test network connectivity within the lab environment.
* Take a snapshot of the configured virtual machine for recovery purposes.

## Lab Environment

The laboratory environment consists of:

* **Host Operating System:** Windows
* **Virtualization Platform:** Oracle VirtualBox
* **Security Testing Operating System:** Kali Linux
* **Network Type:** NAT Network
* **Network Range:** `10.0.0.0/24`

The lab is designed as a controlled virtual environment for cybersecurity learning and practical exercises.

## VirtualBox Configuration

Oracle VirtualBox was used as the virtualization platform for creating and managing the cybersecurity laboratory environment.

The VirtualBox environment was configured to support the Kali Linux virtual machine and the laboratory network.

**Evidence:**

<img width="960" height="540" alt="Screenshot 2026-08-18 152437" src="https://github.com/user-attachments/assets/d638de05-1060-4b38-95c7-9c381784dbdf" />



## NAT Network Configuration

A NAT Network was created in VirtualBox to provide network connectivity for the virtual machines within the cybersecurity laboratory.

The configured network range is:

```text
Network: 10.0.0.0/24
```

This configuration follows the network range specified in the provided lab setup guide.

**Evidence:**

<img width="960" height="540" alt="Screenshot 2026-08-18 152053" src="https://github.com/user-attachments/assets/869f318a-3087-4ec9-b33e-2be546694e2a" />

## Kali Linux Configuration

Kali Linux was imported and configured as the primary cybersecurity testing virtual machine.

The VM was connected to the configured NAT Network through its VirtualBox network adapter.

**Evidence:**

<img width="960" height="540" alt="Screenshot 2026-08-18 010621" src="https://github.com/user-attachments/assets/87f33ea2-7a16-496b-93f4-5bda6c876165" />


## Network Connectivity Testing

After configuring the Kali Linux network settings, connectivity was tested to verify that the network configuration was working correctly.

The IP configuration was checked and network connectivity was verified using appropriate network commands.


## VM Snapshot

After completing the configuration of the Kali Linux virtual machine, a snapshot was taken.

The snapshot provides a restore point that can be used to return the virtual machine to its configured state during future cybersecurity practical exercises.

**Evidence:**

<img width="960" height="540" alt="Screenshot 2026-08-18 163626" src="https://github.com/user-attachments/assets/6e6c54e5-2f2a-454c-821a-83abff6e2af9" />


## Challenges Encountered

During the laboratory setup, some configuration steps required troubleshooting, particularly around the VirtualBox network configuration.

The network settings were reviewed and configured to ensure that the Kali Linux virtual machine was connected to the correct NAT Network.

## Lessons Learned

Through this project, I gained practical experience in:

* Creating and configuring virtual machines using VirtualBox.
* Configuring a NAT Network for a virtual cybersecurity laboratory.
* Configuring network settings in Kali Linux.
* Understanding basic communication between virtual machines.
* Using virtualization to create a controlled environment for cybersecurity practice.
* Using VM snapshots as a recovery point during practical exercises.

## Conclusion

The cybersecurity laboratory environment was successfully configured using VirtualBox and Kali Linux.

The setup provides a controlled environment that can be used for cybersecurity practice, penetration testing exercises, and future practical laboratory activities.

This project also provided hands-on experience with virtualization, network configuration, and the preparation of a safe environment for cybersecurity experimentation.

💡 What I Learned

Through this project, I learned:

1. Virtualization

I learned how VirtualBox can be used to create a controlled environment for cybersecurity practice.

2. Virtual Networking

I learned how to configure a NAT Network and connect a virtual machine to it.

3. Kali Linux Network Configuration

I learned how to check and configure network settings in Kali Linux.

4. VM Snapshots

I learned how snapshots provide a recovery point before performing future practical exercises.

5. Documentation

I learned the importance of documenting configurations, screenshots, challenges, and solutions during a cybersecurity project.

🔐 Security & Ethical Use

This laboratory is intended strictly for educational purposes and authorized security testing.

**🔗 Tools & Resources**

7-Zip: https://7-zip.org/download.html

VirtualBox: https://virtualbox.org/wiki/Downloads

Kali Linux: https://kali.org/get-kali



****👤 Author****

Abdullah

Cybersecurity Student|aspiring penetration tester

linkedln:www.linkedin.com/in/sheriffdeen-abdullah-oganija-a44a8b303





📌 Project Information
Program Name: Cybersecurity at Networkwalks | Week: 01 | Project: Cybersecurity & Pentesting Lab Setup | Repository: GitHub
