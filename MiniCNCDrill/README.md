# Mini Electric Drill

In this project, it will be touched on;

-> Why mini electric drill is required for every designer?  
-> Block Diagram of the concept  
-> Component selection and schematic design

## 1) Why mini electric drill is required for every designer?

First of all, CNC machines tend to take up a relatively large workspace, generate noticeable noise and require manual to specific operational details. In addition, these machines become quite expensive with taxes and extra costs included. With a compact mini electric drill, a designer can manufacture their own 1 & 2 layer PCB's independently at home.
RPM and Drill Test: https://www.youtube.com/watch?v=ZL1vdHt9zGA 

![Berk's Mini CNC Drill](myCNC.png)

## 2) Block Diagram of the Process

![Block Diagram of the Process](myCNCdiagram.png)

## 3) Component Selection and Schematic Design

### a.) Overcurrent and Overvoltage Protection

-> A **30R250 PTC fuse** was used to limit current (2.5A hold; 5A cutoff) to protect the plug. (Plug was manufactured 12V 5A)  
-> An **SMBJ15A TVS diode** is placed to clamp voltage spikes from an unsteady DC source before they can affect the MCU side.

### b.) Buck Converter Circuit

-> XL4016 output voltage was adjusted to **5V** to supply voltage to STM32F103 bluepill.

![XL4016 Typical Application Circuit](XL4016Typical.png)

### c.) MOTOR DRIVER 

-> An **IRLZ44N** logic level MOSFET was selected to drive **12 V RS550 DC Motor**. The reason why I chose IRLZ44N was that its gate could be driven with low voltages (0-3.3V).  
-> An **MBR1545** Schottky diode (rated up to 15A) was connected in parallel across the motor to suppress inductive flyback spikes and protect the surrounding circuitry.

### d.) Current Sense Signal Amplification

-> A **5 mΩ** shunt resistor was chosen to keep the voltage drop and power loss across the sense path to minimum.  
-> An **MCP6002** dual op-amp was used to condition the AC commutator/brush noise around a reference voltage (`Vref`) allowing peak to peak (`max-min`) amplitude tracking to monitor motor load and brush activity.

- How do I scale AC peak to peak values on brush noises?

The clue lies in **slew rate** of MCP6002 (listed in datasheet as 0.6 V/us), which limits how fast the op-amp can slew during sharp switching transients. Meanwhile, one ADC level (Channel 2) samples the potentiometer to set desired PWM duty cycle, while another (Channel 1) samples the current sense signal.

Splitting DMA buffers allow us to read potentiometer and brush noise concurrently so we can monitor rapid peak to peak changes and trigger a buzzer warning when needed. With this approach, peak to peak changes caused by **higher RPM** and **high mechanical load** both increase signal swing, so they are not separated by amplitude. It could be observed in practice by loading the motor shaft at **5000 RPM** versus running unloaded at **10000 RPM** (or applying load at **10000 RPM** to see clear jump in peak to peak value). Turning the potentiometer rapidly also creates brush arcing and increases peak to peak noise.
 

 
- How could MCP6002 have been designed effective with AC coupling?
![MCP6002 Sense Signal Amplifier](sense.png)

- Feeding the first stage output (`OUT1`) through an input resistor into the inverting input (`VINB-`) of channel B with a feedback resistor (`Rf`) from `VOUTB` (`PB0`) to `VINB-` and `VINB+` tied to `Vref` forms a closed loop inverting amplifier centered around `Vref`.
- Rather than slamming against `0` or `3.3V` an open loop comparator, the output oscillates around `Vref` proportionally to the signal, reducing hard rail clipping and delivering the MCU much cleaner, measurable signal on `PB0`.

## ADC FEATURES

### Channel 1 (Sampling Brush Value For Current Sense Signal)
- **ADC Clock** `4MHz` per channel -> `1/4Mhz = 0.25us` per ADC cycle (<1us)
- **Sampling Time:** `1.5 cycles`
- **Conversion Time** `12.5 cycle`
- **Total time per conversion:** `(1.5 + 12.5) x 0.25 = 3.5 us`.   
Briefly, sampling 1.5 cycle lasts 3.5us. (Data is in 0.25us) 

### Channel 2 (Sampling Potentiometer)
- **ADC Clock**: `4MHz`, 0.25us per cycle 
- **Sampling Time** `71.5 cycles`
- **Total Time per Conversion:** `(71.5 + 12.5) x 0.25 = 21 us`
In short, slower sampling window is okay for user potentiometer adjustment which only changes the target PWM pulse width when turned.
  
## Timer FEATURES
- The PWM timer updates duty cycle based on the potentiometer reading, accelerating or decelerating the motor.
- **Prescaler:** `0`
- **Counter Period:** `500`.
- **PWM Frequency:** `(8x10⁶) / 500 = 16kHz`, which sits in secure range (16-20kHz) for driving a brushed DC motor to avoid EMI.
