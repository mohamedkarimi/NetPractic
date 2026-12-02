*This project has been created as part of the 42 curriculum by mokarimi.*

# NetPractice

## Description

NetPractice is a practical networking project from the 42 curriculum designed to introduce the fundamentals of computer networking.

The goal of this project is to understand how networks work by solving a series of networking exercises. Through 10 levels, I learned how to configure network devices, assign IP addresses, connect devices through routers, and troubleshoot network configurations.

The project focuses on understanding how devices communicate within the same network and between different networks by working with simulated network diagrams.

## Concepts Learned

During this project, I studied and practiced the following networking concepts:

- **TCP/IP addressing:** Understanding how IP addresses identify devices on a network.
- **IPv4:** Understanding the structure and representation of IPv4 addresses.
- **Subnet masks:** Identifying the network and host portions of IP addresses.
- **CIDR notation:** Working with prefixes such as `/24`, `/16`, and `/30`.
- **Network and broadcast addresses:** Identifying the boundaries of an IP subnet.
- **Default gateways:** Understanding how devices send traffic to other networks.
- **Routers:** Understanding how routers connect different networks and forward packets.
- **Switches:** Understanding how devices communicate within a local network.
- **TCP/IP model:** Understanding the practical networking model used for Internet communication.
- **Private and public IP addresses:** Understanding their differences and purposes.
- **Subnetting:** Dividing networks into smaller subnets.
- **Network connectivity:** Troubleshooting network configurations to allow devices to communicate.

## OSI Model

The OSI (Open Systems Interconnection) model is a conceptual framework that describes how data travels across a network. It divides network communication into seven layers, each responsible for a specific part of the communication process.

| Layer | Name | Description |
|---|---|---|
| 7 | Application | Provides network services directly to applications. Protocols such as HTTP, HTTPS, DNS, and FTP operate at this layer. |
| 6 | Presentation | Handles data formatting, encoding, encryption, and compression to ensure that data can be understood by the receiving system. |
| 5 | Session | Establishes, manages, and terminates communication sessions between applications. |
| 4 | Transport | Manages end-to-end communication, segmentation, reliability, and flow control. Protocols such as TCP and UDP operate at this layer. |
| 3 | Network | Handles logical addressing and routing packets between different networks. IP operates at this layer. Routers primarily operate here. |
| 2 | Data Link | Handles communication between devices on the same local network, using MAC addresses and frames. Switches primarily operate here. |
| 1 | Physical | Transmits raw bits through physical media such as Ethernet cables, fiber optics, or wireless signals. |

### How the OSI Layers Work Together

When a device sends data over a network, the data passes through the OSI layers from Layer 7 down to Layer 1. Each layer adds information needed for communication.

When the data reaches the receiving device, it passes through the layers in the opposite direction, from Layer 1 up to Layer 7, where the original data is delivered to the application.

This process is known as **encapsulation** on the sender side and **decapsulation** on the receiver side.

## Instructions

### Running the Training Interface

NetPractice is a browser-based networking training interface.

1. Download the NetPractice project files from the 42 project page.
2. Extract the files into a directory of your choice.
3. Open a terminal inside the extracted directory.
4. Run the following command:

```bash
./run.sh
```

The script launches a local web server and opens the training interface in your browser.

If the script does not work, you can launch the interface manually:

```bash
python3 -m http.server 49242
```

Then open the following URL in your browser:

```text
http://localhost:49242
```

### Completing the Levels

- Enter your 42 login in the training interface.
- Complete the 10 networking levels.
- Use the **Check again** button to validate your configurations.
- Once a level is successfully completed, proceed to the next level.
- Use the **Get my config** button to export your configuration before moving to the next level.

### Submission

The project requires 10 exported configuration files, one for each level.

All 10 configuration files must be placed directly at the root of the Git repository.

Make sure to export and save each level's configuration using the **Get my config** button and verify that all 10 files are present before submitting the repository.

## Resources

### Networking Resources

The following resources were used to study and understand networking fundamentals:

- [Cisco - Networking Basics](https://www.cisco.com/)
- [MDN - HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [Cloudflare - What is an IP Address?](https://www.cloudflare.com/learning/network-layer/what-is-an-ip-address/)
- [Cloudflare - What is a Subnet?](https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/)
- [Cloudflare - What is a Router?](https://www.cloudflare.com/learning/network-layer/what-is-a-router/)
- [Cloudflare - What is TCP/IP?](https://www.cloudflare.com/learning/ddos/glossary/tcp-ip/)
- [GeeksforGeeks - OSI Model](https://www.geeksforgeeks.org/computer-networks/osi-model/)
- [GeeksforGeeks - Computer Networking](https://www.geeksforgeeks.org/computer-networks/computer-network-tutorials/)

### AI Usage

AI tools were used as learning and support tools during this project.

They were used to:

- Explain networking concepts such as IP addressing, subnet masks, CIDR notation, subnetting, routers, switches, default gateways, and the OSI and TCP/IP models.
- Help understand the reasoning behind network configurations and troubleshooting.
- Clarify concepts and provide examples to support the learning process.
- Assist in structuring and improving this README documentation.

AI was used as a learning assistant, not as a substitute for understanding the networking concepts. The configurations were studied, tested, and reviewed to ensure that I could understand and explain the solutions during peer evaluation.
