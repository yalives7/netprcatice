*This project has been created as part of the 42 curriculum by sungor.*

# NetPractice

## Description

NetPractice is a networking project designed to help you understand and practice TCP/IP addressing. The goal of this project is to configure small-scale networks by solving various networking problems to make the network function properly.

Through 10 levels of increasing difficulty, you will learn how to:
- Configure IP addresses and subnet masks
- Set up default gateways
- Understand how routers and switches work together
- Apply subnetting concepts to create functional networks

Each level presents a non-functioning network diagram that you must fix by adjusting the available configuration fields until the network operates correctly.

## Instructions

### Compilation

This project does not require compilation. It is a web-based training interface that runs directly in your browser using HTML and JavaScript.

### Installation

1. Download the project files attached to the project's page.
2. Extract the files to your desired folder.

### Execution

1. Open the `index.html` file in your web browser.
   - **Recommended browsers:** Google Chrome or any Chromium-based browser.
   - **Note:** Firefox may not function properly with this tool due to security constraints.
2. Enter your **42 login** in the input field to get your personal configuration.
3. Alternatively, use the **'evaluation'** tab for a random configuration (suitable for evaluations).
4. For each level:
   - Analyze the network diagram and identify the issues.
   - Modify the **unshaded fields** to fix the network configuration.
   - Click **[Check again]** to verify if your configuration is correct.
   - Once successful, click **[Get my config]** to export your configuration.
5. Proceed to the next level after exporting your configuration.

### Exporting Configurations

- After completing each level, always click **[Get my config]** to download your configuration file.
- The exported files are named `levelX.json` (where X is the level number).

### Submission Requirements

- **10 configuration files** (one per level) must be placed at the **root of your Git repository**.
- Files should be named: `level1.json`, `level2.json`, ..., `level10.json`
- Ensure your **login is entered** in the training interface before exporting.

### Evaluation

- During defense, you will need to complete **3 random levels** within a limited time.
- **No external tools** are allowed during evaluation (only a simple calculator like "bc" is permitted).

## Resources

### Networking Concepts Studied

| Concept | Description |
|---------|-------------|
| **TCP/IP Addressing** | The fundamental addressing scheme used in networks, consisting of IP addresses that identify devices on a network. |
| **Subnet Mask** | A 32-bit number that divides an IP address into network and host portions, determining which part of the address refers to the network and which to the host. |
| **Default Gateway** | The router interface that serves as the access point to other networks. Devices send packets to the gateway when the destination is outside their local network. |
| **Routers** | Network devices that forward data packets between different networks, using routing tables to determine the best path. |
| **Switches** | Network devices that connect devices within the same network (LAN), forwarding data based on MAC addresses. |
| **OSI Layers** | The Open Systems Interconnection model, a conceptual framework with 7 layers (Physical, Data Link, Network, Transport, Session, Presentation, Application) that standardizes network communication. |
| **CIDR Notation** | Classless Inter-Domain Routing notation (e.g., /24, /30) used to specify subnet masks in a compact form. |

### Useful References

- [TCP/IP Guide](http://www.tcpipguide.com/) - Comprehensive TCP/IP documentation
- [Subnet Calculator](https://www.subnet-calculator.com/) - Online tool for subnet calculations
- [Cisco Networking Basics](https://www.cisco.com/c/en/us/solutions/small-business/resource-center/networking/networking-basics.html) - Networking fundamentals
- [RFC 791 - Internet Protocol](https://tools.ietf.org/html/rfc791) - Official IP specification

### AI Usage

AI tools were used in this project for the following purposes:
- **Understanding concepts:** Clarifying networking concepts such as subnetting, CIDR notation, and routing.
- **Debugging configurations:** Analyzing why certain network configurations were not working and suggesting fixes.
- **Learning:** Explaining the relationship between IP addresses, subnet masks, and network/host portions.

All configurations were validated through the training interface, and the understanding was reinforced through peer discussions and manual calculations.


