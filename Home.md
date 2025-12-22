# Welcome to the BL3-Gizm0 wiki!

There is an increasing amount of industry interest in IoT devices and technology. Due to this, this space was created to provide a testbed for learning about the ESP32. 

## Selected Hardware

### Chip Selection

The ESP32 is a industry and hobbyist focal point for IoT devices.

The ESP32 is produced by [Expressif](https://www.espressif.com/), a semiconductor company based in China. 

Expressif has several family's of chips that include:
* ESP32
* ESP32-P
* ESP32-C
* ESP32-H
* ESP8266

As this is exploratory research project, the standard **ESP32** is selected

### Expressif Modules 

Expressif also offers [Modules](https://www.espressif.com/en/products/modules) that support their SOCs for each of their family lines.

The advantage of using these modules is that it takes the SoC and places them on a board that provides a variety of supplement features such as:
* RF Matching Antenna
* Source Crystal
* QSPI Flash
* QSPI PSRAM
* and more

### Expressif Devkits

Expressif also offers [Devkits](https://www.espressif.com/en/products/devkits) that act as a carrier board for the purpose of quick prototyping

### Kit selection

When searching for available kits, it was decided to go with a hobbyist kit found on [amazon](https://www.amazon.com/dp/B0CJJH2C2C?smid=AV3WCPW70PEXC&ref_=chk_typ_imgToDp&th=1).

![](https://store.freenove.com/cdn/shop/files/FNK0046B.MAIN.jpg)

The creator of this kit is a company named [FreeNove](https://freenove.com/) and is their [FNK0046 Freenove Super Starter Kit for ESP32](https://store.freenove.com/products/fnk0046)

This kit features the [ESP32-WROVER-E](https://documentation.espressif.com/esp32-wrover-e_esp32-wrover-ie_datasheet_en.pdf) module and a large selection of peripheral to experiment with.

This seems to be a clone of [Expreessif's esp32-devkitc devkit](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32/esp32-devkitc/index.html)

## Development Environment
From investigation, there are several methods for setting a valid development environment for the ESP32

### 1) [The Espressif IDE Plugin](https://docs.espressif.com/projects/espressif-ide/en/latest/downloads.html)
The Expressif IDE is a fork of Eclipse built specifically for Expressif Products. 

Pros:
* Specifically built for Espressif products and is the most streamlined method for building projects for the ESP32 as recommended by manufacture.
* Build tools and Toolchain included in IDE

Cons:
* Forked eclipse versions for MCU manufactures are updated much less frequently and sometimes must live with bugs
* Sometimes more awkward to use than other mainline 'general' environments like Eclipse or VSCode. 
    * This is sometimes down to the induvial user and preference. 

### 2) [The Espressif IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html)
The Espressif IoT Development Framework (ESP-IDF) plugin is a set of APIs for the ESP32 and scripts to operate the tools chain. While the ESP-IDF is used in the ESP-IDE, it can also be used independently. As noted in the [IDF Getting Started Guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html), the plugin can be used with [Eclipse](https://github.com/espressif/idf-eclipse-plugin/blob/master/README.md) and as a [VSCode extension](https://github.com/espressif/vscode-esp-idf-extension/blob/master/README.md)

Pros:
* Portability allows user to operate in pretty much any environment they prefer.
* The standalone build and flashing scripts are well maintained and have large community approval.

Cons:
* User must setup their own toolchain and build tools.

![block diagram](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/_images/what-you-need.png)

### 3) [Arduino IDE]( https://docs.freenove.com/projects/fnk0046/en/latest/fnk0046/codes/C/Preface.html#programming)
A large amount of the hobbyist market uses the Arduino IDE with a lot of success.

Pros:
* Most streamlined method of getting straight into building a project
* WIDE community support for various examples and projects.
    * Freenove's examples use Arduino IDE and language for their tutorial.

Cons:
* Abstraction of HAL hides a lot of setup of the ESP32
* Personally, have not seen the Arduino IDE in a professional setting. 


## (WIP) Security Concerns

### [CVE-2024-42483](https://nvd.nist.gov/vuln/detail/CVE-2024-42483)
A vulnerability in the ESP-NOW wifi stack possibly allowed attackers to execute "replay attacks". Espressif has addressed the flaw and updated the ESP-NOW stack to close the vulnerability.

### [CVE-2025-27840](https://nvd.nist.gov/vuln/detail/cve-2025-27840)
[Tarlogic](https://www.tarlogic.com/news/hidden-feature-esp32-chip-infect-ot-devices/) released a report of non-documented Bluetooth HCL commands that could possibly lead to unauthorized access to sensitive information. 

[Esspressif has released a response](https://www.espressif.com/en/news/response_esp32_bluetooth) stating that this is a not a 'backdoor' vulnerability access and undocumented commands can not be accessed remotely. Said commands are also mentioned to not compromise security and are for debug information only. However, Esspressif has committed to removing the commands in a future update.

Tarlogic and other outlets have since updated their reports to replace 'backdoor' with 'undocumented feature'. While Esspressif's response can be viewed with skepticism, others in the community have noted otherwise. [1](https://cheriot.org/auditing/backdoor/2025/03/09/no-esp32-style-backdoor.html) [2](https://darkmentor.com/blog/esp32_non-backdoor/). Ultimately,  it is up to the user to investigate this for themselves. 

### General "Backdoors"
As Espressif is a Chinese company, they are subject to the speculation of inserting possible backdoors into their chipsets, IDE and tools. As of writing, there seems to be no confirmed evidence of this. Again, it is up to the user to investigate this for themselves. 

https://www.nozominetworks.com/blog/flaws-in-espressif-esp-now-allow-attackers-to-replay-communications

## Reference Links
* [Freenove Github](https://github.com/Freenove)
* [Freenove FNK0046 Tutorial](https://docs.freenove.com/projects/fnk0046/en/latest/)
* [Freenove Github Super Starter Kit Files](https://github.com/Freenove/Freenove_Super_Starter_Kit_for_ESP32)
* [Espressif Github](https://github.com/espressif)
* [Espressif WROVER Docs](https://www.espressif.com/en/support/documents/technical-documents?keys=&field_type_tid%5B%5D=681)
    * [WROVER Datasheet](https://documentation.espressif.com/esp32-wrover-e_esp32-wrover-ie_datasheet_en.pdf)
* [Espressif ESP32 Docs](https://www.espressif.com/en/support/documents/technical-documents?keys=&field_type_tid%5B%5D=492)
    * [ESP32 Datasheet](https://documentation.espressif.com/esp32_datasheet_en.pdf)
    * [ESP32 Technical Reference Manual](https://documentation.espressif.com/esp32_technical_reference_manual_en.pd) 
* [Espressif IDF Getting Started](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html)
* [Espressif Dev Kit Getting Started](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32/esp32-devkitc/user_guide.html)
* [Espressif IDE Guide](https://docs.espressif.com/projects/espressif-ide/en/latest/downloads.html)




[WROVER_MODULE]:(https://www.espressif.com/sites/default/files/modules/ESP32-WROVER-E%20L.png)