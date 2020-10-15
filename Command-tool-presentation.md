# Command tool - Presentation

## Prerequesite

This program runs on Nucleo board *STM32L476RG*, with shield *PCB_E592V01A*.

The LR1110 must be a *LoRa Basics Modem-E* (and not a *LR1110 Transceiver*).

You will also need a computer running a terminal application through **serial port** (like Tera Term, screen, putty,...) configured with baud rate of **115200 bps**.

## Usage

To start using the application, please follow the steps described below:

1. Connect the Nucleo board to the computer through USB cable
1. If not yet done, drag and drop the binary file on the Nucleo board (available [here](https://gitlab.semtech.com/pre-release/lora-basics-modem-e/lora-basics-modem-e-evk-demo-application/-/wikis/Command-tool-Presentation#binaries))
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

* Tips to use the tool are available 
* Several sequences are described 
* Integration with Node-RED application server is available

## Binaries

| Version | File |
| ------ | ------ |
| 1.0.0 |  |
