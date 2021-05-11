# Command tool - Presentation

## Prerequesite

This program runs on Nucleo board *STM32L476RG*, with shield *PCB_E592V01A*.

The LR1110 must be a *LoRa Basics Modem-E* (and not a *LR1110 Transceiver*).

You will also need a computer running a terminal application through **serial port** (like Tera Term, screen, putty,...) configured with baud rate of **115200 bps**.

## Usage

To start using the application, please follow the steps described below:

1. Connect the Nucleo board to the computer through USB cable
1. If not yet done, drag and drop the binary file on the Nucleo board
1. Start your terminal application on the computer, for serial communication with baud rate configured to 115200 bps

At this point, if you press the reset button of the Nucleo board, you will see the welcome message:

```bash
Reset event (reset count: 005b)
>> Version: v0.12.0 (2020-09-17T15:23:28+02:00)
Commit number: bf6143fddf6921a9f13f856997522044adb4fe9f
Build date: 2020-09-17T13:27:46+00:00
List of commands available using 'list_programs'
>>
```

And you can start enter commands.

## How-to

The following pages might be of interest to go one step further:

* Tips to use the tool are [available here](https://github.com/Lora-net/lr1110_evk_demo_app/wiki/Command-tool---Basic-usage)
* Several sequences are [described here](https://github.com/Lora-net/lr1110_evk_demo_app/wiki/Command-tool---Sequences)
* Integration with Node-RED application server is [available here](https://github.com/Lora-net/lr1110_evk_demo_app/wiki/Command-tool---Node-RED-application-server-example)

## Binaries

| Version | File |
| ------ | ------ |
| 1.4.1 | [Command tool v1.4.1](files/command-tool/lr1110_modem_command_tool_v1.4.1.bin "Command tool v1.4.1") |
| 1.2.0 | [Command tool v1.2.0](files/command-tool/lr1110_modem_command_tool_v1.2.0.bin "Command tool v1.2.0") |
| 1.0.0 | [Command tool v1.0.0](files/command-tool/lr1110_modem_command_tool_v1.0.0.bin "Command tool v1.0.0") |

## Changelog

### [v1.4.1] 2021-05-07

#### Added

* Acquisition mode `full_beacon` for program `WifiPassiveScan`
* Program `WifiInterpretExtendedFullResults` that interpret Wi-Fi result types *Extended Full*
* Program `WifiGenerateStreamFromExtendedFullResults` that generates TLV streams from Wi-Fi result types *Extended Full*
* `GetConnectionTimeoutStatus`
* `GetAvailableDatarate`
* `GetNetworkType` and `SetNetworkType`
* `GetNbTrans` and `SetNbTrans`
* `EnableLbt` and `DisableLbt`
* `GetStreamRedundancyRate` and `SetStreamRedundancyRate`
* `Calibrate`
* Add TLV stream generators from geolocation results:
  * `WifiGenerateStreamFromBasicMacTypeChannelResults`
  * `WifiGenerateStreamFromBasicCompleteResults`
  * `GnssGenerateStreamFromNav`

#### Changed

* Upgrade LR1110 Modem-E driver to v3.0.0
* Use the HAL layer compatible with driver Modem-E v1.1.7
* `SystemReboot` checks the driver returned code
* Modify `GetVersion` to print the functionality value

#### Removed

* `TestBusyLoop`
* `TestWatchdog`
* `WriteAuxreg32`
* `ReadAuxreg32`
* `EnableHardwareDebarker`
* `DisableHardwareDebarker`

### [v1.2.0] 2020-11-02

#### Changed

* Upgrade modem driver to v2.0.1
* Add a warning in the `SetADRProfile` when calling it for custom profile
* `GnssScanAutonomous` takes a new argument `search_mode`

#### Fixed

* SNR parsing for downlink

### [v1.0.0] 2020-10-12

#### Added

* Commands LR1110 Modem
