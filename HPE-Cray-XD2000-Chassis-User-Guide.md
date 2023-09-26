# HPE Cray XD2000 System 

The HPE Cray XD2000 System is a dense, Multiserve platform that packs incredible performance and workload flexibility into a small data center space. The system offers a density-optimized, shared infrastructure with a flexible scale-out architecture. The system supports a variety of workloads from remote site system to large HPC clusters and everything in between.

**Chassis**
* The HPE Cray v2240 or v2277 chassis occupies 2U space in the rack.
* HPE Cray v2240 Chassis-This Model supports 240V power supplies
* HPE Cray v2277 Chassis-This model supports 2277 power supplies for the specific request in NA

**Server node**
* HPE Cray XD225v Server-1U, dual-processor AMD server node
* HPE Cray XD295v Server-2U, dual-processor AMD server node
* HPE Cray XD220v Server-1U, dual-processor Intel server node

> NOTE: Do not merge XD220v server with XD225v/XD295v server in the same chassis.

# Component identification  
## System components
![1](https://github.com/Vikassirige/My-new-one/assets/143825639/a8e66c98-cd8d-4562-85bc-515c420c3de5)

| Item | Description |
--- | ---
| 1 | Chassis cover |
| 2 | 1U server node |
| 3 | 2U server node |
| 4 | Server blank |
| 5 | Chassis |
| 6 | Hard drive backplane cage |
| 7 | CRPS Power supply |
| 8 | Driver cage blank |
| 9 | PSU Blank |
| 10 | Power distribution board module |


## Front panel components
**HPE Cray v2240 Chassis**

![2](https://github.com/Vikassirige/My-new-one/assets/143825639/eeae66ef-75ee-4a42-8d19-0765f68bf33c)

| Item | Description |
--- | ---
| 1 | Left - Front Ear Panel |
| 2 | 4x2.5" HDD (linked to Node 1 and 2) |
| 3 | 4x CRPS PSU (240 Voltage) |
| 4 | 4x2.5" HDD (linked to Node 3 and 4) |
| 5 | Right - Front Ear Panel |

**HPE Cray v2277 Chassis**

![3](https://github.com/Vikassirige/My-new-one/assets/143825639/44d03e94-d88a-4734-bcba-eac6b9e43f44)

| Item | Description |
--- | ---
| 1 | Left - Front Ear Panel |
| 2 | 4x2.5" HDD (linked to Node 1 and 2) |
| 3 | 4x CRPS PSU (277 Voltage) |
| 4 | 4x2.5" HDD (linked to Node 3 and 4) |
| 5 | Right - Front Ear Panel |

**No drives configuration - HPE Cray v2240 Chassis**

![4](https://github.com/Vikassirige/My-new-one/assets/143825639/20106a42-9c09-4d49-94e2-5f0cc86339ee)

| Item | Description |
--- | ---
| 1 | Left - Front Ear Panel |
| 2 | 2x HDD Bezel blank |
| 3 | 1x CRPS PSU (240 Voltage) |
| 4 | 3x PSU Bezel blank |
| 5 | Right - Front Ear Panel |

**No drives configuration - HPE Cray v2277 Chassis**

![5](https://github.com/Vikassirige/My-new-one/assets/143825639/f48cc625-113e-4027-bed8-40babf57b81e)


| Item | Description |
--- | ---
| 1 | Left - Front Ear Panel |
| 2 | 2x HDD Bezel blank |
| 3 | 1x CRPS PSU (277 Voltage) |
| 4 | 3x PSU Bezel blank |
| 5 | Right - Front Ear Panel |

### PSU numbering

![6](https://github.com/Vikassirige/My-new-one/assets/143825639/29f1786a-c544-44b9-a05b-912857838c52)

### Drive numbering

**1U node system**

![7](https://github.com/Vikassirige/My-new-one/assets/143825639/77ce5541-4350-4856-8849-9e1bd422222a)

**2U node system**

![8](https://github.com/Vikassirige/My-new-one/assets/143825639/775765d5-1696-4016-9d14-007d5174a999)

## Front panel LEDs and buttons

![9](https://github.com/Vikassirige/My-new-one/assets/143825639/3bc06f86-ef1d-42a5-a718-c3f02a097883)

| Item | Description | Status | Definition |
--- | --- | --- | --- 
| 1 | Node 2 UID Button/LED | Solid Blue | Enable Unit Identified |
| | | Flashing Blue | Unit identified by remote command trigger |
| | | Off | Disable Unit Identified |
| 2 | Node 1 UID button/LED | Solid Blue | Enable Unit Identified |
| | | Flashing Blue | Unit identified by remote command trigger |
| | | Off | Disable Unit Identified |
| 3 | Node 2 health LED | Solid green | Operate in normal Status |
| | | Solid red | System in Urgent Status |
| | | Flashing red | System in Critical Status |
| | | Flashing amber | System Degraded |
| | | Off | System Power OFF |
| 4 | Node 1 health LED | Solid green | Operate in normal Status |
| | | Solid red | System in Urgent Status |
| | | Flashing red | System in Critical Status |
| | | Flashing amber | System Degraded |
| | | Off | System Power OFF |
| 5 | Power supply health LED | Solid green | +12V output ON and OK|
| | | Off | No AC power to all power supplies |
| | | Flashing green | 1. AC presents / Only +12VSB on (PS off) or PSU in Smart standby mode |
| | | |2. Power Supply FW updating |
| | | Solid amber | 1. AC cord unplugged or AC power lost; with a second power supply in parallel still with AC input power |
| | | | 2. Power supply critical event causing a shutdown, OTP, OCP, UVP, Fan Fail |
| | | Flashing amber | Power supply warning events where the power supply continues to operate; high temp, high current, slow fan |
| 6 | Node 3 UID button/LED | Solid Blue | Enable Unit Identified |
| | | Flashing Blue | Unit identified by remote command trigger |
| | | Off | Disable Unit Identified | 
| 7 | Node 4 UID button/LED | Solid Blue | Enable Unit Identified |
| | | Flashing Blue | Unit identified by remote command trigger |
| | | Off | Disable Unit Identified | 
| 8 | Node 3 health LED | Solid green | Operate in normal Status |
| | | Solid red | System in Urgent Status |
| | | Flashing red | System in Critical Status |
| | | Flashing amber | System Degraded |
| | | Off | System Power OFF |
| 9 | Node 4 health LED | Solid green | Operate in normal Status |
| | | Solid red | System in Urgent Status |
| | | Flashing red | System in Critical Status |
| | | Flashing amber | System Degraded |
| | | Off | System Power OFF |

### Chassis UID LED

The chassis UID LED is used to locate a particular chassis when it is deployed in a dense rack with other equipment. When the UID LED of any of the servers installed in the chassis is activated, the chassis UID LED also flashes blue. Activating the UID LED allows an onsite technician to quickly identify a chassis for maintenance tasks.

### UID button functionality

The UID button can be used to display the Server Health Summary when the server will not power on.

## Rear panel components

![10](https://github.com/Vikassirige/My-new-one/assets/143825639/d36f32b0-0079-4961-865a-93d1f6fc635b)

| Item | Description |
--- | ---
| 1 | 1U Node #4 |
| 2 | 4 Internal power passthrough jumper cords (rear end) |
| 3 | 1U Node #2 |
| 4 | 1U Node #1 |
| 5 | 1U Node #3 |

![11](https://github.com/Vikassirige/My-new-one/assets/143825639/8f31243f-c6bc-4475-8588-54a37a0da2c8)

| Item | Description |
--- | ---
| 1 | Server Blank |
| 2 | 4 Internal power passthrough jumper cords (rear end) |
| 3 | Server Blank |
| 4 | Node #1 |
| 5 | Node #3 |

![12](https://github.com/Vikassirige/My-new-one/assets/143825639/022c7906-7c74-442a-8e6e-66ed955d8a7a)

| Item | Description |
--- | ---
| 1 | 2U Node #3 |
| 2 | 4 Internal power passthrough jumper cords (rear end) |
| 3 | 2U Node #1 |

## Rear panel LEDs and buttons of node server

![13](https://github.com/Vikassirige/My-new-one/assets/143825639/4342e963-1b16-4a59-a2bc-eb2d7584eabd)

| Item | Description | Status | Definition |
--- | --- | --- | ---
| 1 | Node Power Button / LED | Blinking amber (1Hz) | If power button is pressed, waiting period is over for stand-by mode |
| | | Blinking amber (0.5Hz) | System in abnormal fault |
| | | Solid amber | System in stand-by mode |
| | | Blinking green (1Hz) | Waiting system DC on |
| 2 | NIC link LED (Left) | Green | 1 Gbps connection |
| | | Off | 100 Mbps connection|
| | | NIC activity LED (Right) | Green or flashing green | Network activity |
| | | Off | No network activity |
| 3 | BMC link LED (Left) | Green | 1 Gbps connection |
| | | Off | 100 Mbps connection|
| | | BMC activity LED (Right) | Green or flashing green | Network activity |
| | | Off | No network activity |
| 4 | Node UID button/LED | Solid blue | Enable Unit Identified |
| | | Flashing blue | Unit identified by remote command trigger |
| | | Off | No network activity |
| 5 | Health LED | Green | System ready and operates in normal |
| | | Off | AC power disconnected / System power off in normal |
| | | Flashing red | Critical System alarms|
| | | Red | System alarms Urgently |
| | | Flashing amber | System Degraded |

### Node rear panel components

**1U node**

| Item | Description |
--- | ---
| 1 | PCIe expansion card assembly (left, R1) |
| 2 | OCP 3.0 card assembly |
| 3 | VGA connector |
| 4 | Management port |
| 5 | PCIe expansion card assembly (right, R2) |
| 6 | NIC port |
| 7 | USB 3.0 port |

**2U node**

| Item | Description |
--- | ---
| 1 | PCIe expansion card assembly (left, R4) |
| 2 | USB 3.0 port |
| 3 | PCIe expansion card assembly (right, R2) |
| 4 | NIC port |
| 5 | Management port |
| 6 | VGA connector |
| 7 | PCIe expansion card assembly (left, R5) |
| 8 | OCP 3.0 card assembly |


## Server node numbering

**1U system: Server node numbering**

**2U system: Server node numbering**


## Server node orientation

The server nodes have left or right different cable direction when installing into 8SFF drive configuration. The following image shows the instruction on the node cover.


**Figure 1: 1U node 1 and 2**


**Figure 2: 1U node 3 and 4**


**Figure 3: 2U node 1**


**Figure 4: 2U node 3**

The no drive server configuration has no nodes between left and right side.

## Drive configurations 

The HPE Cray XD2000 system supports the following drive configurations:
*8SFF U.2 NVMe drive configuration
*Drives are allocated equally across all server nodes

## Node-to-drive association and drive numbering

The drive cage is structured into two drive boxes. Each drive box is assigned to a specific node number. Install drives only in the drive box that has the associated server node installed.

**1U node system**


**1U server SKU**
* Node 1 > Box 1, drives 1 and 2
* Node 2 > Box 1, drives 3 and 4
* Node 3 > Box 2, drives 1 and 2
* Node 4 > Box 2, drives 3 and 4

**2U node system**

**2U server SKU**
* Node 1 > Box 1, drives 1, 2, 3 and 4
* Node 3 > Box 2, drives 1, 2, 3, and 4

## SFF drive carrier LED

| Item | Description | Status | Definition |
--- | --- | --- | ---
| 1 | Locate | Flashing Blue (4Hz with 50% duty cycle) | Drive is locating |
| | | Off | Drive is not locating |
| 2 | Activity | Solid green | Drive is online and configured |
| | | Flashing green (4Hz with 50% duty cycle) | Data is being transferred |
| | | Off | Drive is not online |
| | Fault | Solid amber | Drive has failed |
| | | Flashing amber (1Hz with 50% duty cycle) | Drive is under rebuild |
| | | Off | Drive is running normally |

## Fan numbering 

Each node supports four non-hot-plug, dual-rotor fans.

**1U system**


**2U system**


## Direct liquid cooling system

For more DLC details, see HPE Cray XD Direct Liquid Cooling System Site Preparation User and Maintenance Guide.

## Power distribution board module components

| Item | Description |
--- | ---
| 1 | Power backplane |
| 2 | Node connector |
| 3 | High speed NVMe signal cable connector (option for 8SFF configuration)|
| 4 | Temperature sensor cable connector |
| 5 | Power supply connector |
| 6 | HDD backplane power cable connector (option for 8SFF configuration) |
| 7 | Left and right ear – UID connectors Component |

# Operations

## Power up the server

**About this task**

HPE Cray XD2000 series chassis firmware will not initiate an automatic power-up sequence when the servers are installed.
Use one of the following methods to power up each server:

* Use a virtual power button selection through BMC.
* Press and release the Power On/Standby button.

When the server goes from standby mode to full power mode, the server power LED changes from amber to green.

## Power down the server

Before powering down the server for any upgrade or maintenance procedures, perform a backup of critical server data and programs.

> IMPORTANT: When the server is in standby mode, auxiliary power is still being provided to the system.

To power down the server, use one of the following methods:
* Press and release the Power On/Standby button.

  This method initiates a controlled shutdown of applications and the OS before the server enters standby mode.
* Press and hold the Power On/Standby button for more than 4 seconds to force the server to enter standby mode.

  This method forces the server to enter standby mode without properly exiting applications and the OS. If an application stops responding, you can use this method to force a shutdown.
* Use a virtual power button selection through BMC.

This method initiates a controlled remote shutdown of applications and the OS before the server enters standby mode.

Before proceeding, verify that the server is in standby mode by observing that the system power LED is amber.

## Power capping

Server power capping is useful when you want to hold the actual used system power to a specific amount. This amount might be lower than what the system configuration might maximally use. The power capping feature in the HPE Cray XD2000 series chassis operates at the server enclosure (chassis) level.

## Remove the hot-plug drive

**About this task**

The SFF U.2 NVMe drives use the common carrier.

> CAUTION: To prevent improper cooling and thermal damage, do not operate the system unless all bays are populated with either a component or a blank.

**Procedure**
1. Back up all the server data on the drive.
2. Determine the status of the drive from drive LED definition.
3. Press the handle release button (callout 1), and then use the drive handle to pull the drive out of the bay (callout 2).



## Remove the power supply

> CAUTION: Do not mix power supplies with different efficiency and wattage in the chassis. Install only one type of power supply. Verify that all power supplies have the same part number and label color. The system becomes unstable and may shut down when it detects mismatched power supplies.

Before removing the power supply, note the configuration and possible impact to the system.

* If two power supplies are installed, removal or failure of one of the power supplies might result in throttling or shutdown of the server nodes.
* Power supply 2 is hot-swappable only if power supply 1 is installed.

1. Press the retaining clip along the direction of the arrow.
2. Pull up the handle.
3. Pull out the power supply at the same time.

   The power supply takes considerable force to remove.

## Remove the server blank

**About this task**

> CAUTION: To prevent improper cooling and thermal damage, do not operate the system unless all bays are populated with either a component or a blank.

**Procedure**

1. Press and hold the server blank latch.
2. Slide the server blank out of the bay.

## Remove the server

**About this task**

> CAUTION: To avoid accidentally dropping the server, observe the following:
> * Always support the bottom of the server when removing and sliding it into the server bay.
> * Do not use the release lever as a handle to carry the server.

**Procedure**

1. **Power down the server.**
2. Make sure that the server Do not remove when POWER BUTTON LED is green.


3. If installed, disconnect the tube set.
4. Disconnect all peripheral cables from the server.
5. Remove the server:

   a. Loosen the release lever thumbscrew (callout 1).

   b. Use the release lever to pull the server out of the bay (callout 2).


6. Place the server on a flat, level work surface.

## Extend the chassis from the rack

**Prerequisites**

> WARNING: To reduce the risk of personal injury or equipment damage, be sure that the rack is adequately stabilized before extending a component from the rack.

Before you perform this procedure, make sure that you have a T-25 Torx screwdriver available.

**Procedure**

1. If the chassis has a DLC-enabled server installed—a server that uses a cooling loop instead of a heatsink—do the following:

   a. **Power down the server.**

   b. Disconnect each power cord from the power source.

   c. Disconnect each power cord from the chassis.

   d. Disconnect the tube set.

   e. Disconnect all peripheral cables from the servers and chassis.

2. Loosen the bezel ear screw.
3. Use the bezel ear screw to pull the chassis out of the rack until the rack rail lock is engaged.

## Remove the chassis from the rack

**Prerequisites**

> WARNING: To reduce the risk of personal injury or equipment damage, be sure that the rack is adequately stabilized before extending a component from the rack.

* Before you perform this procedure, make sure that you have a T-25 Torx screwdriver available.
* Before you perform this procedure, review the:
  - **Rack warnings and cautions**
  - **Server warnings and cautions**

* A fully populated chassis is heavy. Hewlett Packard Enterprise recommends removing the external chassis components before removing the chassis from the rack.

**Procedure**

1. **Power down the server.**
2. Remove all power: 

   a. Disconnect each power cord from the power source. 

   b. Disconnect each power cord from the chassis. 

3. If installed, disconnect the tube set.
4. Disconnect all peripheral cables from the servers and chassis.
5. Label the drives before removing them. The drives must be returned to their original location.
6. Remove all drives.
7. Remove all power supplies.
8. If installed, remove all server blanks.
9. Remove all servers.
10. **Extend the chassis from the rack:**

    a. Loosen the bezel ear screw (callout 1).

    b. Use the bezel ear latches to pull the chassis out of the rack until the rack rail lock is engaged (callout 2).



11. Remove the chassis from the rack:

    a. Press and hold the chassis release latches (callout 1).

    b. Slide the chassis out of the rack (callout 2).


12. Place the chassis on a sturdy, level surface.

## Remove the chassis cover

**Prerequisites**

> WARNING: To reduce the risk of personal injury from hot surfaces, allow the drives and the internal system components to cool before touching them.

> CAUTION: To prevent damage to electrical components, take the appropriate anti-static precautions before beginning any installation, removal, or replacement procedure. Improper grounding can cause electrostatic discharge.

**About this task**

Before you perform this procedure, make sure that you have a T-10 Torx screwdriver available.

**Procedure**
1. **Power down the servers**
2. Remove all power:

   a. Disconnect each power cord from the power source.

   b. Disconnect each power cord from the chassis.

3. If installed, disconnect the tube set.
4. Disconnect all peripheral cables from the servers and chassis.
5. Do one of the following:

   a. **Extend the chassis from the rack.**

   b. **Remove the chassis from the rack.**

6. Remove the chassis cover:

   a. Loosen the screws (callout 1).

   b. To disengage the chassis cover from the chassis, slide the panel towards the rear chassis and lift it up off the chassis (callout 2).



## Install the chassis cover

**Prerequisites**

Before you perform this procedure, make sure that you have a T-10 Torx screwdriver available.

**Procedure**

1. Place the chassis cover on top of the chassis (callout 1).
2. Tighten the screws (callout 2).

3. Perform the post-installation or maintenance steps for chassis cover removal.

## Install the chassis into the rack

**Prerequisites**

* Before you perform this procedure, make sure that you have a T-25 Torx screwdriver available.
* Before you perform this procedure, review the:
  - **Rack warnings and cautions**
  - **Server warnings and cautions**

**Procedure**

1. Slide the chassis into the rack (callout 1) until the bezel ears are flushed against the rack columns (callout 2).

2. Install the following components:

   a. Install all drives.

   b. Install all power supplies.

   c. If removed, install all server blanks.

   d. Install all servers.

3. Connect all peripheral cables to the servers and chassis.
4. If removed, connect the tube set.
5. Connect each power cord to the chassis.
6. Connect each power cord to the power source.
7. Employ industry best practices in routing and managing the rear panel cables and power cords.
8. Secure the chassis to the rack:

   a. Open the bezel ear latch.

   b. Tighten the bezel ear screw.


9. **Power up the server.**

## Install the server blank

**Procedure**

1. Put the other side of the latch on the server blank on the left edge of the chassis (callout 1).
2. Slide the server blank into the bay (callout 2).

## Install the server 

**About this task**

> CAUTION: To avoid accidentally dropping the server, observe the following:
> * Always support the bottom of the server when removing and sliding it into the server bay.
> * Do not use the release lever as a handle to carry the server.
> * Check that all node cover screws are fixed well before you plug node server into the chassis slot.
> * Check high speed NVMe signal cable connector location before you plug node server into the chassis slot.

**Procedure**

1. Determine the correct orientation for the server installation.
2. If you are installing a server in a system that is operational with fewer than four servers, remove the server blank.
3. Install the server:

   a. Slide the server into the chassis (callout 1).

   b. Close the release lever (callout 2).

   c. Tighten the release lever thumbscrew (callout 3).
Operations


4. Connect all peripheral cables to the server.
5. If removed, connect the tube set.
6. **Power up the server.**


# Setup

