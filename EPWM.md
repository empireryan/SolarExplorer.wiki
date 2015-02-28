#The EPWM Module

***

[[https://github.com/empireryan/SolarExplorer/blob/fsmIntegration/images/epwms.png | height = 400px]]
[[https://github.com/empireryan/SolarExplorer/blob/fsmIntegration/images/epwm.png | width = 500px]]

#The modules
***
##Time-base (TB)

* Scale the time-base clock (TBCLK) relative to the system clock (SYSCLKOUT). Configure the PWM time-base counter (TBCTR) frequency or period.
* Set the mode for the time-base counter:
	* count-up mode: used for asymmetric PWM
	* count-down mode: used for asymmetric PWM
	* count-up-and-down mode: used for symmetric PWM

* Configure the time-base phase relative to another ePWM module.
* Synchronize the time-base counter between modules through hardware or software. 
* Configure the direction (up or down) of the time-base counter after a synchronization event. 
* Configure how the time-base counter will behave when the device is halted by an emulator. 
* Specify the source for the synchronization output of the ePWM module:
	* Synchronization input signal
	* Time-base counter equal to zero
	* Time-base counter equal to counter-compare B (CMPB)
	* No output synchronization signal generated.

##Counter-compare (CC)

* Specify the PWM duty cycle for output EPWMxA and/or output EPWMxB
* Specify the time at which switching events occur on the EPWMxA or EPWMxB output

##Action-qualifier (AQ)

* Specify the type of action taken when a time-base or counter-compare submodule event occurs:
	* No action taken
	* Output EPWMxA and/or EPWMxB switched high
	* Output EPWMxA and/or EPWMxB switched low
	* Output EPWMxA and/or EPWMxB toggled
* Force the PWM output state through software control 
* Configure and control the PWM dead-band through software

##Dead-band (DB)

* Control of traditional complementary dead-band relationship between upper and lower switches
* Specify the output rising-edge-delay value
* Specify the output falling-edge delay value
* Bypass the dead-band module entirely. In this case the PWM waveform is passed through without modification.

##PWM-chopper (PC)

* Create a chopping (carrier) frequency.
* Pulse width of the first pulse in the chopped pulse train.
* Duty cycle of the second and subsequent pulses.
* Bypass the PWM-chopper module entirely. In this case the PWM waveform is passed through without modification.

#Trip-zone (TZ)

* Configure the ePWM module to react to one, all, or none of the trip-zone pins . • Specify the tripping action taken when a fault occurs:
	* Force EPWMxA and/or EPWMxB high
	* Force EPWMxA and/or EPWMxB low
	* Force EPWMxA and/or EPWMxB to a high-impedance state
* Configure EPWMxA and/or EPWMxB to ignore any trip condition.
	* Configure how often the ePWM will react to each trip-zone pins : – One-shot
	* Cycle-by-cycle
* Enable the trip-zone to initiate an interrupt. 
* Bypass the trip-zone module entirely.

#Event-trigger (ET)
* Enable the ePWM events that will trigger an interrupt.
* Enable ePWM events that will trigger an ADC start-of-conversion event.
* Specify the rate at which events cause triggers (every occurrence or every second or third occurrence)
* Poll, set, or clear event flags

***

# Calculating Period and Frequency

Calculating PWM Period and Frequency
The frequency of PWM events is controlled by the time-base period (TBPRD) register and the mode of the time-base counter. Figure 6 shows the period (Tpwm) and frequency (Fpwm) relationships for the up-count, down-count, and up-down-count time-base counter modes when when the period is set to 4 (TBPRD = 4). The time increment for each step is defined by the time-base clock (TBCLK) which is a prescaled version of the system clock (SYSCLKOUT).
The time-base counter has three modes of operation selected by the time-base control register (TBCTL):
### Up-Down-Count Mode:
In up-down-count mode, the time-base counter starts from zero and increments until the period (TBPRD) value is reached. When the period value is reached, the time-base counter then decrements until it reaches zero. At this point the counter repeats the pattern and begins to increment.
### Up-Count Mode:
In this mode, the time-base counter starts from zero and increments until it reaches the value in the period register (TBPRD). When the period value is reached, the time-base counter resets to zero and begins to increment once again.
### Down-Count Mode:
In down-count mode, the time-base counter starts from the period (TBPRD) value and decrements until it reaches zero. When it reaches zero, the time-base counter is reset to the period value and it begins to decrement once again.

***

#Time-Base Clock Synchronization
The TBCLKSYNC bit in the peripheral clock enable registers allows all users to globally synchronize all enabled ePWM modules to the time-base clock (TBCLK). When set, all enabled ePWM module clocks are started with the first rising edge of TBCLK aligned. For perfectly synchronized TBCLKs, the prescalers for each ePWM module must be set identically.

The proper procedure for enabling ePWM clocks is as follows: 
1. Enable ePWM module clocks in the PCLKCRx register
2. Set TBCLKSYNC= 0
3. Configure ePWM modules 4. Set TBCLKSYNC=1

#Trip Zone
@TODO: cover trip zone and include a code example

## Constant Definitions Used in the Code Examples
```C
// TBCTL (Time-Base Control)
// = = = = = = = = = = = = = = = = = = = = = = = = = =
// TBCTR MODE bits
#define TB_COUNT_UP 0x0
#define TB_COUNT_DOWN 0x1
#define TB_COUNT_UPDOWN 0x2
#define TB_FREEZE 0x3
// PHSEN bit
#define TB_DISABLE 0x0
#define TB_ENABLE 0x1
// PRDLD bit
#define TB_SHADOW 0x0
#define TB_IMMEDIATE 0x1
// SYNCOSEL bits
#define TB_SYNC_IN 0x0
#define TB_CTR_ZERO 0x1
#define TB_CTR_CMPB 0x2
#define TB_SYNC_DISABLE 0x3
// HSPCLKDIV and CLKDIV bits
#define TB_DIV1 0x0
#define TB_DIV2 0x1
#define TB_DIV4 0x2
// PHSDIR bit
#define TB_DOWN 0x0
#define TB_UP 0x1
// CMPCTL (Compare Control)
// = = = = = = = = = = = = = = = = = = = = = = = = = =
//
LOADAMODE and LOADBMODE bits
#define CC_CTR_ZERO 0x0
#define CC_CTR_PRD 0x1
#define CC_CTR_ZERO_PRD 0x2 #
define CC_LD_DISABLE 0x3
// SHDWAMODE and SHDWBMODE bits
#define CC_SHADOW 0x0
#define CC_IMMEDIATE 0x1
// AQCTLA and AQCTLB (Action-qualifier Control)
// = = = = = = = = = = = = = = = = = = = = = = = = = =
// ZRO, PRD, CAU, CAD, CBU, CBD bits

#define AQ_NO_ACTION 0x0
#define AQ_CLEAR 0x1
#define AQ_SET 0x2
#define AQ_TOGGLE 0x3
// DBCTL (Dead-Band Control)
// = = = = = = = = = = = = = = = = = = = = = = = = = =
// MODE bits
#define DB_DISABLE 0x0
#define DBA_ENABLE 0x1
#define DBB_ENABLE 0x2
#define DB_FULL_ENABLE 0x3
// POLSEL bits
#define DB_ACTV_HI 0x0
#define DB_ACTV_LOC 0x1
#define DB_ACTV_HIC 0x2
#define DB_ACTV_LO 0x3 // PCCTL (chopper control)
// = = = = = = = = = = = = = = = = = = = = = = = = = =
    // CHPEN bit
#define CHP_ENABLE 0x0
#define CHP_DISABLE 0x1
// CHPFREQ bits
#define CHP_DIV1 0x0
#define CHP_DIV2 0x1
#define CHP_DIV3 0x2
#define CHP_DIV4 0x3
#define CHP_DIV5 0x4
#define CHP_DIV6 0x5
#define CHP_DIV7 0x6
#define CHP_DIV8 0x7
// CHPDUTY bits
#define CHP1_8TH 0x0
#define CHP2_8TH 0x1
#define CHP3_8TH 0x2
#define CHP4_8TH 0x3
#define CHP5_8TH 0x4
#define CHP6_8TH 0x5 #
define CHP7_8TH 0x6
// TZSEL (Trip-zone Select)
// = = = = = = = = = = = = = = = = = = = = = = = = = =
// CBCn and OSHTn bits
#define TZ_ENABLE 0x0
#define TZ_DISABLE 0x1
// TZCTL (Trip-zone Control)
// = = = = = = = = = = = = = = = = = = = = = = = = = =
// TZA and TZB bits
#define TZ_HIZ 0x0
#define TZ_FORCE_HI 0x1
#define TZ_FORCE_LO 0x2
#define TZ_DISABLE 0x3
// ETSEL (Event-trigger Select)
// = = = = = = = = = = = = = = = = = = = = = = = = = =
// INTSEL, SOCASEL, SOCBSEL bits
#define ET_CTR_ZERO 0x1
#define ET_CTR_PRD 0x2
#define ET_CTRU_CMPA 0x4
#define ET_CTRD_CMPA 0x5
#define ET_CTRU_CMPB 0x6
#define ET_CTRD_CMPB 0x7
// ETPS (Event-trigger Prescale)
// = = = = = = = = = = = = = = = = = = = = = = = = = =
// INTPRD, SOCAPRD, SOCBPRD bits
#define ET_DISABLE 0x0
#define ET_1ST 0x1
#define ET_2ND 0x2
#define ET_3RD 0x3
```
