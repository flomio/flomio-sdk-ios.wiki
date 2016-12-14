This post will document the Flomio Communication Protocol. The Flomio Comm Protocol is the method by which our IoT devices (readers, powertags, etc) exchange instructions with their host. Specific command structures that related to NFC, BLE, and UHF RFID are adopted. These include but not limited to [PCSC Lite](https://pcsclite.alioth.debian.org/api/group__API.html), [EMV](https://www.dropbox.com/sh/5o7zqdfakdsskz7/AABf6KWBHE1I7AozuZ-A8cYra?dl=1), [EPC Gen2](http://www.gs1.org/sites/default/files/docs/epc/uhfc1g2_2_0_0_standard_20131101.pdf), and the [PixMob](https://github.com/yummytech/flomio_apps_ios/blob/master/PowerTag/Headers/PixmobConnect-Public/) API.

## Message Structure

![pasted image at 2016_12_13 04_51 am](https://cloud.githubusercontent.com/assets/693705/21135442/e934fc2e-c0ef-11e6-8f0e-4cd11ff19c50.png)
```
// Message Length Boundaries
#define FLOMIO_MIN_MESSAGE_LENGTH               3
#define FLOMIO_MAX_MESSAGE_LENGTH               256

// Message Protocol
#define FLOMIO_MESSAGE_OPCODE_POSITION          0
#define FLOMIO_MESSAGE_SUBOPCODE_POSITION       1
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

## Info Subopcodes
```
// Flomio Info subopcodes
typedef enum
{
    FLOMIO_INFO_HW_REV = 0,
    FLOMIO_INFO_SW_REV,
    FLOMIO_STATUS_BATTERY,
    FLOMIO_STATUS_SNIFFTHRESH,
    FLOMIO_STATUS_SNIFFCALIB
} flomio_info_opcodes_t;

// Flomio Sniffer subopcodes
typedef enum
{
    FLOMIO_SNIFF_CONFIG_INCREMENT_THRESHOLD = 0,
    FLOMIO_SNIFF_CONFIG_DECREMENT_THRESHOLD,
    FLOMIO_SNIFF_CONFIG_RESET_THRESHOLD,
    FLOMIO_SNIFF_CONFIG_SET_MAX_THRESHOLD
} flomio_sniff_config_opcodes_t;
```

## Misc Subopcodes
```
// FloBLE Misc subopcodes
typedef enum {
    WRISTBAND_HAPTIC_EVT,
    WRISTBAND_SW1_EVT,
    WRISTBAND_SW2_EVT,
    WRISTBAND_SW3_EVT,
    WRISTBAND_SW4_EVT,
    WRISTBAND_ORIENTATION_EVT,
    WRISTBAND_MOTION_EVT,
    WRISTBAND_WIRELESS_CHARGING_EVT,
} wristbandStatus_t;
```

## BLE Subopcodes
```
// Flomio BLE subopcodes
typedef enum
{
    FLOMIO_BLE_DISCONNECT_OP = 0,
} flomio_ble_opcodes_t;
```

## NFC Supopcodes
```
// Flomio NFC subopcodes
typedef enum
{
    // General NFC commands
    COMM_START 			= 0x80,
    COMM_END 			= 0x81,
    NFC_TEST_CONFIG 	= 0x82,
    TRF_SETTINGS  		= 0x83,
    
    // P2P Commands
    P2P_START_CMD 		= 0xA0,
    P2P_STOP_CMD 		= 0xA1,
    P2P_PUSH_PAYLOAD 	= 0xA2,
    
    // CE Commands
    CE_START_CMD 		= 0xC0,
    CE_STOP_CMD 		= 0xC1,
    CE_NDEF_CONFIG 		= 0xC2,
    
    // RW Commands
    RW_START_CMD 		= 0xE0,
    RW_STOP_CMD 		= 0xE1,
    RW_FORMAT_PAYLOAD 	= 0xE2,
    RW_WRITE_TAG 		= 0xE3
    
}tNFCControllerCommands;

// States for all NFC protocol state machines
typedef enum {
    NFC_STATE_IDLE = 0,
    NFC_TARGET_WAIT_FOR_ACTIVATION,
    NFC_PROTOCOL_ACTIVATION,
    NFC_PARAMETER_SELECTION,
    NFC_DATA_EXCHANGE_PROTOCOL,
    NFC_MIFARE_DATA_EXCHANGE_PROTOCOL,
    NFC_DEACTIVATION,
    NFC_DISABLED
} tNfcState;

typedef union {
    struct
    {
        uint8_t bNfcModePoll 	: 1;
        uint8_t bNfcModeListen 	: 1;
        uint8_t bReserved		: 1;
    }bits;
    uint8_t ui8Byte;
} tNfcMode;
```