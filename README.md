*This project has been created as part of the 42 curriculum by lmatthes.*

# NetPractice

## Description

NetPractice is an interactive networking exercise designed to build a practical understanding of TCP/IP networking and IPv4 network configuration.

The project consists of 10 levels, each presenting a different simulated network topology that must be configured so that the required devices can communicate correctly.

The exercises cover IP addressing, subnetting, default gateways, routing, and the configuration of network devices such as routers and switches.

## Instructions

### Running the Training Interface

Extract the provided project files and launch the training interface from the project directory:

```bash
./run.sh
```

The script starts a local web server and opens the training interface in your browser.

Enter your 42 login to generate your personal configuration and select the **Training** tab to begin.

If the script does not work, you can start the server manually:

```bash
python3 -m http.server 49242
```

Then open the following address in your browser:

```text
http://localhost:49242
```

### Completing the Levels

The project consists of 10 levels. For each level:

1. Configure the network by modifying the available fields according to the given objectives.
2. Click **Check again** to validate your configuration.
3. Once the level is successfully completed, click **Get my config** to export the configuration.
4. Save the exported file at the root of the repository before proceeding to the next level.

### Submission

The repository must contain **10 exported configuration files**, with exactly one configuration file corresponding to each level.

During the evaluation, three random levels must be completed within a limited amount of time. External tools are not permitted during the evaluation; a basic calculator such as `bc` is allowed.

## Resources

### Networking Concepts

The project covers the following networking concepts:

- TCP/IP addressing
- IPv4 addresses and subnet masks
- CIDR notation and subnetting
- Network and host identification
- Default gateways
- Routing and routing tables
- Routers and switches
- OSI model and network layers

### References

- [Cloudflare – What Is an IP Address?](https://www.cloudflare.com/learning/network-layer/what-is-an-ip-address/)
- [Cloudflare – What Is a Subnet?](https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/)
- [Cloudflare – What Is a Router?](https://www.cloudflare.com/learning/network-layer/what-is-a-router/)

### Use of AI

AI was used as a supplementary learning tool throughout the project to clarify networking concepts, explain unfamiliar configurations, and troubleshoot incorrect network setups while working through the levels.

The assistance focused primarily on understanding IP addressing, subnet masks, subnetting, default gateways, routing tables, and the roles of routers and switches.

All configurations were tested and validated using the NetPractice training interface.