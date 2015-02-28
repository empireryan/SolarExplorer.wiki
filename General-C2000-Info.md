#The F2803x Piccolo Mocrocontroller
***
##### Table of Contents  
[Description](https://github.com/empireryan/SolarExplorer/wiki/General-C2000-Info#description)  
[Why The Piccolo?](https://github.com/empireryan/SolarExplorer/wiki/General-C2000-Info#why-is-the-piccolo-the-right-µc-for-the-hybrid-inverter)<br>
[Features](https://github.com/empireryan/SolarExplorer/wiki/General-C2000-Info#features)  
[Control Peripherals](https://github.com/empireryan/SolarExplorer/wiki/General-C2000-Info#control-peripherals)  
[Voltage Regulation](https://github.com/empireryan/SolarExplorer/wiki/General-C2000-Info#on-chip-voltage-regulator)  
[Crystal](https://github.com/empireryan/SolarExplorer/wiki/General-C2000-Info#crystal-oscillator)  
[Pin Descriptions](https://github.com/empireryan/SolarExplorer/wiki/General-C2000-Info#pin-descriptions)  
<a name="headers"/>
## Headers

#Description
The F2803x Piccolo family of microcontrollers provides the power of the C28xTM core and Control Law Accelerator (CLA) coupled with highly integrated control peripherals in low pin-count devices. This family is code-compatible with previous C28x-based code, as well as providing a high level of analog integration.
An internal voltage regulator allows for single-rail operation. Enhancements have been made to the HRPWM module to allow for dual-edge control (frequency modulation). Analog comparators with internal 10-bit references have been added and can be routed directly to control the PWM outputs. The ADC converts from 0 to 3.3-V fixed full-scale range and supports ratio-metric VREFHI/VREFLO references. The ADC interface has been optimized for low overhead and latency.

![](https://github.com/empireryan/SolarExplorer/blob/fsmIntegration/images/package.png)
#Why is the Piccolo the Right µC for the Hybrid Inverter?

1. Tight integration with the Solar Explorer development platform has allowed us an invaluable test-bed during the early development stages
2. The CLA, Control Law Accelerator, allows for offloading 'low-level' control tasks to a co-processor giving the main CPU headroom to perform intelligent 'high-level' control.

	The C28x control law accelerator is a single-precision (32-bit) floating-point unit that extends the capabilities of the C28x CPU by adding parallel processing. The CLA is an independent processor with its own bus structure, fetch mechanism, and pipeline. Eight individual CLA tasks, or routines, can be specified. Each task is started by software or a peripheral such as the ADC, an ePWM, or CPU Timer 0. The CLA executes one task at a time to completion. When a task completes the main CPU is notified by an interrupt to the PIE and the CLA automatically begins the next highest-priority pending task. The CLA can directly access the ADC Result registers and the ePWM+HRPWM registers. Dedicated message RAMs provide a method to pass additional data between the main CPU and the CLA.
3. Cost - the C2000 family, and in particular the F2803x can be had for about 4$ for the entry level, and less than $9 for the top-shelf
4. Support - Because the Piccolo family is designed for real time control, we get access to a host of materials well-suited for our needs such as:
	* TI Digital Power Library, offering digital compensator implementations, floating point math libraries, and more
	* Solar Explorer integration - see above
	* Real-time debugging over JTAG allows for on-the-fly tuning of control parameters

#Features

* High-Efficiency 32-Bit CPU ( TMS320C28xTM) - 60 MHz (16.67-ns Cycle Time)
	* 16x16and32x32MACOperations
	* 16x16DualMAC
	* Harvard Bus Architecture
	* Atomic Operations
	* Fast Interrupt Response and Processing - Unified Memory Programming Model
	* Code-Efficient (in C/C++ and Assembly)
* Programmable Control Law Accelerator (CLA)
	* 32-Bit Floating-Point Math Accelerator
	* Executes Code Independently of the Main CPU
* Little Endian
* JTAG Boundary Scan Support
* Low Cost for Both Device and System:
	* Single 3.3-V Supply
	* No Power Sequencing Requirement
	* Integrated Power-on Reset and Brown-out
* Reset
	* Low Power
	* No Analog Support Pins
* Clocking:
	- Two Internal Zero-pin Oscillators
	- On-Chip Crystal Oscillator/External Clock Input
	- Dynamic PLL Ratio Changes Supported
	- Watchdog Timer Module
	- Missing Clock Detection Circuitry
* Up to 45 Individually Programmable, Multiplexed GPIO Pins With Input Filtering
* Peripheral Interrupt Expansion (PIE) Block That Supports All Peripheral Interrupts
* Three 32-Bit CPU Timers
* Independent 16-Bit Timer in Each ePWM Module
* On-Chip Memory
	* Flash, SARAM, OTP, Boot ROM Available
* Code-Security Module
* 128-Bit Security Key/Lock
	* Protects Secure Memory Blocks
	* Prevents Firmware Reverse Engineering • Serial Port Peripherals
	* One SCI (UART) Module
	* Two SPI Modules
	* One Inter-Integrated-Circuit (I2C) Bus
	* One Local Interconnect Network (LIN) Bus
	* One Enhanced Controller Area Network (eCAN) Bus
* Enhanced Control Peripherals
	* Enhanced Pulse Width Modulator (ePWM)
	* High-Resolution PWM (HRPWM) Module
	* Enhanced Capture (eCAP) Module
	* High-Resolution Input Capture (HRCAP) Module
	* Enhanced Quadrature Encoder Pulse (eQEP) Module
	* Analog-to-Digital Converter (ADC)
	* On-Chip Temperature Sensor
	* Comparator
* Advanced Emulation Features
	* Analysis and Breakpoint Functions – Real-Time Debug via Hardware
* 2803x Packages
	* 56-Pin RSH Very Small Quad Flatpack (No Lead) (VQFN)
	* 64-Pin PAG Thin Quad Flatpack (TQFP)
	* 80-Pin PN Low-Profile Quad Flatpack (LQFP)	

#Control Peripherals
The devices support the following peripherals that are used for embedded control and communication:

###ePWM: 
The enhanced PWM peripheral supports independent/complementary PWM generation, adjustable dead-band generation for leading/trailing edges, latched/cycle-by-cycle trip mechanism. Some of the PWM pins support the HRPWM high resolution duty and period features. The type 1 module found on 2803x devices also supports increased dead-band resolution, enhanced SOC and interrupt generation, and advanced triggering including trip functions based on comparator outputs.
## eCAP: 
The enhanced capture peripheral uses a 32-bit time base and registers up to four programmable events in continuous/one-shot capture modes.This peripheral can also be configured to generate an auxiliary PWM signal.
### eQEP:
 The enhanced QEP peripheral uses a 32-bit position counter, supports low-speed measurement using capture unit and high-speed measurement using a 32-bit unit timer. This peripheral has a watchdog timer to detect motor stall and input error detection logic to identify simultaneous edge transition in QEP signals.
### ADC: 
The ADC block is a 12-bit converter. It has up to 16 single-ended channels pinned out, depending on the device. It contains two sample-and-hold units for simultaneous sampling.
## Comparator: 
Each comparator block consists of one analog comparator along with an internal 10-bit reference for supplying one input of the comparator.
### HRCAP: 
The high-resolution capture peripheral operates in normal capture mode via a 16- bit counter clocked off of the HCCAPCLK or in high-resolution capture mode by utilizing built-in calibration logic in conjunction with a TI-supplied calibration library.
###SPI: 
The SPI is a high-speed, synchronous serial I/O port that allows a serial bit stream of programmed length (one to sixteen bits) to be shifted into and out of the device at a programmable bit-transfer rate. Normally, the SPI is used for communications between the MCU and external peripherals or another processor. Typical applications include external I/O or peripheral expansion through devices such as shift registers, display drivers, and ADCs. Multi-device communications are supported by the master/slave operation of the SPI. The SPI contains a 4-level receive and transmit FIFO for reducing interrupt servicing overhead.
###SCI: 
The serial communications interface is a two-wire asynchronous serial port, commonly known as UART. The SCI contains a 4-level receive and transmit FIFO for reducing interrupt servicing overhead.
###I2C: 
The inter-integrated circuit (I2C) module provides an interface between a MCU and other devices compliant with Philips Semiconductors Inter-IC bus (I2C-bus®) specification version 2.1 and connected by way of an I2C-bus. External components attached to this 2-wire serial bus can transmit/receive up to 8-bit data to/from the MCU through the I2C module. The I2C contains a 4-level receive and transmit FIFO for reducing interrupt servicing overhead.
###eCAN: 
This is the enhanced version of the CAN peripheral. It supports 32 mailboxes, time stamping of messages, and is CAN 2.0B-compliant.
LIN: LIN 1.3 or 2.0 compatible peripheral. Can also be configured as additional SCI port

#On-Chip Voltage Regulator

	Although the core and I/O circuitry operate on two different voltages, these devices have an on-chip voltage regulator (VREG) to generate the VDD voltage from the VDDIO supply. This eliminates the cost and space of a second external regulator on an application board. Additionally, internal power-on reset (POR) and brown-out reset (BOR) circuits monitor both the VDD and VDDIO rails during power-up and run mode.

	A linear regulator generates the core voltage (VDD) from the VDDIO supply. Therefore, although capacitors are required on each VDD pin to stabilize the generated voltage, power need not be supplied to these pins to operate the device. Conversely, the VREG can be disabled, should power or redundancy be the primary concern of the application.

# Using the On-chip VREG

To utilize the on-chip VREG, the VREGENZ pin should be tied low and the appropriate recommended operating voltage should be supplied to the VDDIO and VDDA pins. In this case, the VDD voltage needed by the core logic will be generated by the VREG. Each VDD pin requires on the order of 1.2 μF (minimum) capacitance for proper regulation of the VREG. These capacitors should be located as close as possible to the VDD pins.	

# Disabling the On-chip VREG

To conserve power, it is also possible to disable the on-chip VREG and supply the core logic voltage to the VDD pins with a more efficient external regulator. To enable this option, the VREGENZ pin must be tied high.

#Crystal Oscillator

The typical specifications for the external quartz crystal (fundamental mode, parallel resonant) are listed in Table 3-17. Furthermore, ESR range = 30 to 150 Ω.
![](https://github.com/empireryan/SolarExplorer/blob/fsmIntegration/images/crystal.png)

#Pin Descriptions
![](https://github.com/empireryan/SolarExplorer/blob/fsmIntegration/images/pinTable1.png)
![](https://github.com/empireryan/SolarExplorer/blob/fsmIntegration/images/pinTable2.png)
![](https://github.com/empireryan/SolarExplorer/blob/fsmIntegration/images/pinTable3.png)
![](https://github.com/empireryan/SolarExplorer/blob/fsmIntegration/images/pinTable4.png)
![](https://github.com/empireryan/SolarExplorer/blob/fsmIntegration/images/pinTable5.png)
![](https://github.com/empireryan/SolarExplorer/blob/fsmIntegration/images/pinTable6.png)