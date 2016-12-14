This post will document the Flomio Communication Protocol. The Flomio Comm Protocol is the method by which our IoT devices (readers, powertags, etc) exchange instructions with their host. Specific command structures that related to NFC, BLE, and UHF RFID are adopted. These include but not limited to [PCSC Lite](https://pcsclite.alioth.debian.org/api/group__API.html), [EMV](https://www.dropbox.com/sh/5o7zqdfakdsskz7/AABf6KWBHE1I7AozuZ-A8cYra?dl=1), [EPC Gen2](http://www.gs1.org/sites/default/files/docs/epc/uhfc1g2_2_0_0_standard_20131101.pdf), and the [PixMob](https://github.com/yummytech/flomio_apps_ios/blob/master/PowerTag/Headers/PixmobConnect-Public/) API.

## Message Structure

![pasted image at 2016_12_13 04_51 am](https://cloud.githubusercontent.com/assets/693705/21135442/e934fc2e-c0ef-11e6-8f0e-4cd11ff19c50.png)
```
// Message Length Boundaries
#define FLOMIO_MIN_MESSAGE_LENGTH               3
#define FLOMIO_MAX_MESSAGE_LENGTH               256  //opcode, sub-opcode, and length

// Message Protocol
#define FLOMIO_MESSAGE_OPCODE_POSITION          0
#define FLOMIO_MESSAGE_SUB_OPCODE_POSITION      1
#define FLOMIO_MESSAGE_LENGTH_POSITION          2
#define FLOMIO_MESSAGE_PAYLOAD_POSITION         3
```
## Main Opcodes
```
typedef enum
{
   FLOMIO_INFO_OP = 0xFB,           // 251
   FLOMIO_MISC_OP = 0xFC,           // 252
   FLOMIO_BLE_OP = 0xFD,            // 253
   FLOMIO_NFC_OP = 0xFE        	    // 254
} flomio_opcode_t;
```


