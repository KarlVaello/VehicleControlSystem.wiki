## Introduction
The data transfer set for VCS is based on a multipoint network that allows receiving and sending the information of all the units of the vehicle.

The meta is get the quickest and reliable communication as posible. Some message could be critical

It is based on RS-485 as a physical layer and has its own data exchange and interpretation protocol. In addition the system has implemented in its software a quality control of data that prevents the input of incorrect data in the system.

This system has two separate communication sites, one dedicated to the movement and control of the vehicle and another to comfort. This division gives stability and stability for a correct operation of the propulsion system.

![](https://github.com/KarlVaello/VCS/blob/master/Documentation/UnitCommunication_diagram.png)

Each communication is formed by two pairs of twisted wires. One of the pairs is dedicated for the data transfer and another for the reception.

The data transmission is controlled by software and depends on the rest of the modules, one module can not send information at the same time as another. And when a module is sent information the rest will wait for it to finish sending information.

On the CCU software the class <unitCommunication>, responsible for performing all data exchange processes.

## Data protocol
It is based on the exchange of 14-byte frame (15 * 8 = 120 bits).
The frame format is as follows:

|**Pos**| **Field name** |**Length (bits)** | **Purpose**             |
|:-----:| :------------- |:-----------------|:------------------------|
| 1     | Start Frame    | 8 bits           | Start frame             |
| 2     | Receiver ID    | 8 bits           | Receiver of the message.|
| 3     | Source ID      | 8 bits           | Sender of the message.  |
| 4     | Data ID        | 8 bits           | Data ID                 |
| 5     | D0             | 8 bits           | 1st byte of data        |
| 6     | D1             | 8 bits           | 2nd byte of data        |
| 7     | D2             | 8 bits           | 3th byte of data        |
| 8     | D3             | 8 bits           | 4th byte of data        |
| 9     | D4             | 8 bits           | 5th byte of data        |
| 10    | D5             | 8 bits           | 6th byte of data        |
| 11    | D6             | 8 bits           | 7th byte of data        |
| 12    | D7             | 8 bits           | 8th byte of data        |
| 13    | V0             | 8 bits           | 1st byte of verification|
| 14    | V1             | 8 bits           | 2nd byte of verification|
| 15    | End Frame      | 8 bits           | End frame (0x00)        |

Start Frame: it is the first bite that is send. The fist bite mark the start of a message, all modules are in reading mode, so if one module read this bite will not send a communication. There is a possibility that two (or more) modules send a message at exactly same time so it is the unique form of collision we will find. 
The next 7 bits represents message priority, priority help us to discard messages in case of collision.

Receiver ID: Represents the receiver of the message. For example, CCU has 0x00 as a ID, EmCU 0x00...

Source ID: Represents who send the message.

Data ID: Data specification.

D0-D7: Data (8 * 8 = 64 bits )

V0 and V1: Verification bits. More info on :Message data error detection: section

End Frame: Represent the end of a message, al bits 0.



### Message data error detection

It is based on **Checksum**:
The first 10 bytes are sum on decimal format (0 - 2560) and tis value is stored on the last two bytes.

To know if the message is valid, unitCommunication class sum (decimal format) of the 5 to 12 bytes and then the value is compared to the value on the verification bytes (V0 and V1).