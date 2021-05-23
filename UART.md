

# UART protocol
Basic specifications 9600baud. 

The MCU uses two UART communication channels, one for SCU communication, the other for ground command & monitoring purpose aux UART connector. Both serial connections functions identical, commands and return values are exact the same.


# UART command list overview

## Read commands
| command                       | Function                                | return value                                   | parameter |
| ----------------------------- | --------------------------------------- | ---------------------------------------------- | --------- |
| [rdt](UART-read-commands#rdt) | current RTC datetime                    | Str 'YYYY-MM-DD HH:MM:SS'                      |           |
| [rdm](UART-read-commands#rdm) | debug mode                              |                                                |           |
| [rom](UART-read-commands#rom) | operation mode                          | Str 'RECOVERY', 'SCIENCE'                      |           |
| [rsc](UART-read-commands#rsc) | read charger status                     | Str                                            |           |
| [rsg](UART-read-commands#rsg) | read gauge status                       | Str                                            |           |
| [rsl](UART-read-commands#rsl) | system status log                       | Str                                            |           |
| [rsp](UART-read-commands#rsp) | power switches modes                    | Str                                            |           |
| [rst](UART-read-commands#rst) | temperature sensor dump                 | 'a' or 0-14                                    |           |
| [rsi](UART-read-commands#rsi) | read i2c lock status                    | none                                           |           |
| [ris](UART-read-commands#ris) | ignition status                         | Str 'standby', 'charging', 'charged', 'failed' |           |
| [rta](UART-read-commands#rta) | read keep alive & wakeup timer settings | none                                           |           |


## Write commands
| command                        | Function                      | parameter                | return |
| ------------------------------ | ----------------------------- | ------------------------ | ------ |
| [wlf](UART-write-commands#wlf) | frontlight LED                | int 0-255                |        |
| [wlb](UART-write-commands#wlb) | backlight LED                 | int 0-255                |        |
| [wdn](UART-write-commands#wdn) | set datetime now              | Str '2017_9_16_20_14_00' |        |
| [wdr](UART-write-commands#wdr) | set recovery datetime         | Str '2017_9_16_20_14_00' |        |
| [wux](UART-write-commands#wux) | usb x mass storage power      | 0 (off) or 1 (on)        |        |
| [wua](UART-write-commands#wua) | usb a mass storage power      | 0 (off) or 1 (on)        |        |
| [wub](UART-write-commands#wub) | usb b mass storage power      | 0 (off) or 1 (on)        |        |
| [wps](UART-write-commands#wps) | write power science           | 0 (off) or 1 (on)        |        |
| [wsd](UART-write-commands#wsd) | scu sd mass storage selection | 1 or 2                   |        |
| [wvs](UART-write-commands#wvs) | write vibration sequence      | 58_10_10_10_58_10_10_10  |        |
| [wit](UART-write-commands#wit) | write ignition threshold      | 0-30 Volts               |        |

## Execute commands

| command                            | Function                                      | parameter | return |
| ---------------------------------- | --------------------------------------------- | --------- | ------ |
| [evg](UART-execute-commands#evg)   | vibration motor go                            |           |        |
| [evs](UART-execute-commands#evs)   | vibration motor stop                          |           |        |
| [etk](UART-execute-commands#etk)   | SCU keepalive timer                           | int sec   |        |
| [etw](UART-execute-commands#etw)   | SCU wakeup timer                              | int sec   |        |
| [eiv](UART-execute-commands#eiv)   | arc cap charge target voltage                 | int V     |        |
| [eia](UART-execute-commands#eia)   | abort charging                                | -         |        |
| [eii](UART-execute-commands#eii)   | request ignition with target voltage          | int V     |        |
| [eit](UART-execute-commands#eit)   | test ignition without arc                     | -         |        |
| [er42](UART-execute-commands#er42) | trip watchdog to reset                        | -         |        |
| [edm](UART-execute-commands#edm)   | 1 = enable debug mode, 0 = disable debug mode | -         |        |