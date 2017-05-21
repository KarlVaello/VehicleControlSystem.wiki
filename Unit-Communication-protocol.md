## Introduction
The data transfer set for VCS is based on a multipoint network that allows receiving and sending the information of all the units of the vehicle.

It is based on RS-485 as a physical layer and has its own data exchange and interpretation protocol. In addition the system has implemented in its software a quality control of data that prevents the input of incorrect data in the system.

![](https://github.com/KarlVaello/VCS/blob/master/Documentation/UnitCommunication_diagram.png)

On the CCU software the class <unitCommunication>, responsible for performing all data exchange processes.


## Data protocol
It is based on the exchange of 12-byte frame (12 * 8 = 96 bits).
The frame format is as follows:

|**Pos**| **Field name** |**Length (bits) **| **Purpose**             |
|:-----:| :------------- |:-----------------|:------------------------|
| 1     | Start Frame    | 8 bits           | Start frame             |
| 2     | Receiver ID    | 8 bits           | Receiver of the message.|
| 3     | Source ID      | 8 bits           | Sender of the message.  |
| 4     | Data ID        | 8 bits           | Data ID                 |
| 5     | D0             | 8 bits           | 1st byte of data        |
| 6     | D1             | 8 bits           | 2nd byte of data        |
| 7     | D2             | 8 bits           | 4th byte of data        |
| 8     | D3             | 8 bits           | 5th byte of data        |
| 9     | D4             | 8 bits           | 6th byte of data        |
| 10    | D5             | 8 bits           | 7th byte of data        |
| 11    | D6             | 8 bits           | 8th byte of data        |
| 12    | V0             | 8 bits           | 1st byte of verification|
| 13    | V1             | 8 bits           | 2nd byte of verification|
| 14    | End Frame      | 8 bits           | 0x00                    |


### Message data error detection

It is based on **Checksum**:
The first 10 bytes are sum on decimal format (0 - 2560) and tis value is stored on the last two bytes.

To know if the message is valid, unitCommunication class sum (decimal format)of the first 10 bytes and then the value is compared to the value on the last two bytes (V0 and V1).