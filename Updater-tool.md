# Updater tool

## Introduction

The updater tool is only available for the following configuration:

* NUCLEO-L476RG development board
* LR1110 shield (available in EVK)
* Touschscreen (optional)

## Operations

To use this tool, the user can download the binary file through :

* The drag-and-drop flash programming (if enabled)
* A tool like STM32 ST-Link Utility

As soon as the binary is downloaded, the update process begins.

The user can get information about the update status through the following interfaces:

* LEDs: an orange LED is on during the update and a green LED indicates that the update is successful (or a red LED if something went wrong)
* COM port: if there is a terminal connected to the COM port exposed by the NUCLEO board, information can be read (bitrate set to 921600 bps)
* Touchscreen (if connected): the status is displayed on the screen

## Binaries

* [Update to firmware 0x0303](files/updater-tool/lr1110_updater_tool_v1.0.0_trx_0x0303.zip "Update to firmware 0x0303")
* [Update to firmware 0x0302](files/updater-tool/lr1110_updater_tool_v1.0.0_trx_0x0302.zip "Update to firmware 0x0302")
