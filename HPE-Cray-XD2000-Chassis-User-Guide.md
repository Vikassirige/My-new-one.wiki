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

> Note: Do not merge XD220v server with XD225v/XD295v server in the same chassis.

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

![7](https://github.com/Vikassirige/My-new-one/assets/143825639/8b3a1f91-8cab-42bf-88b5-33514dd01a5f)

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



