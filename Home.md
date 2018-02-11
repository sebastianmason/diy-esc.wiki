<h1>TableOfContents</h1>

<li>[[Home|#home]]</li>
<li>Preliminary Knowledge

<ul><li>What Is An ESC?</li>
<li>MOSFETs: An Introduction</li>
<li>Basic Motor Theory</li>
<li>Knowing When To Commutate</li></ul></li>
<li>Required Tools And Equipment</li>
<li>Hardware

<ul><li>Circuit Elements</li>
<li>Driving The MOSFETs</li>
<li>Safety Issues</li></ul></li>
<li>Software

<ul><li>Programming The MCU</li>
<li>Pin Definitions</li>
<li>Motor Startup Tuning</li>
<li>Debugging</li></ul></li>
<li>References</li>
</ul>

<h1>Home - QUT Brushless Controller</h1>



<p></p>

<h2>Introduction</h2>

<p>The information presented in this wiki aims to be a comprehensive guide to designing and using a brushless controller with the supplied source code. It is also possible to reprogram off-the-shelf brushless ESCs using this wiki as a guide.</p></markdown-widget>
        </div>

<h1>Preliminary Knowledge</h1>

<p>This section is for people new to ESCs, or those that need a refresher on basic ESC theory.</p>

<div ng-if="!wikiCtrl.error" class="maia-col-10 ng-scope">
          <hr>
<h1>What Is An ESC?</h1>



<p></p>


<b>Figure 1. Turnigy K-Force 40A Brushless ESC</b>
<p></p>

<p>ESC stands for electronic speed controller. The term is most often used in the remote control industry. High-end RC vehicles utilise a modular design where parts can easily be replaced if they fail, and help with troubleshooting. An ESC is usually an enclosed unit (often just shrink-wrap, as above), with connections for power, output (motor), and input, usually in the form of standard logic-level RC servo pulses, as shown below, with 1-&gt;2ms pulses representing 0-&gt;100% speed control (or in some designs, full reverse -&gt; stop -&gt; full forward)</p>



<p></p>


<b>Figure 2. Standard Servo Pulse Waveforms</b>
<p></p>

<p>There are variations of ESCs, and can be designed for either brushed or brushless motor. This wiki is dedicated to brushless ESCs only. An off-the-shelf ESC is a perfectly respectable solution to driving a brushless motor, but often times engineers or hobbyists will want to customise the firmware, develop additional functionality, receive system feedback and real-time diagnostics, or incorporate the ESC into the main design of a project (i.e. use the same PCB). It also allows customisation of the drive stage to accommodate for larger/smaller motors.</p>

<p>Using this wiki and the accompanying source code, the user should be able to develop a robust, customisable brushless ESC to meet their specific project demands.</p></markdown-widget>
        </div>

<div ng-if="!wikiCtrl.error" class="maia-col-10 ng-scope">
          <hr>
<h1>MOSFETs: An Introduction</h1>

<p>Whether you have never used a MOSFET before, or simply need a quick summary to refresh your memory, this section should get you up to speed with using MOSFETs in your ESC design.</p>

<h2>MOSFET As A Switch</h2>

<p>A MOSFET is very similar in operation to a bipolar-junction transistor, but is voltage controlled rather than current controlled. In can also operate in it's linear region, similar to a BJT in an amplifier, but is rarely used in this way. It finds it's main use as a very fast, electronically activated switch, with very large voltage and current handling capabilities. Due to their speed and efficiency, they are ideal for applications like motor speed control using pulse width modulation (PWM). The circuit symbol for an N-channel MOSFET is shown below.</p>



<p></p>


<b>Figure 1. Simple MOSFET circuit symbol (N-channel pictured).</b>
<p></p>

<p>A MOSFET has 3 connections: gate, source, and drain, with substrate connected internally. Voltage between gate and source (V<sub>gs</sub>) controls the current flow from drain to source. A MOSFET will not conduct in the reverse direction, but due to their construction, most have an inherent reverse diode which prevents them from surge currents such as from an inductor discharging. MOSFETs can be made in different ways which determine how they operate. Only enhancement mode MOSFETs will be discussed in this wiki, both N-channel and P-channel. An N-channel device is most similar in operation to an NPN transistor, and vis with P-channel and PNP. Due to the electrical characteristics, the easiest way to switch an N-MOS is on the low side of a load, and a P-MOS on the high side, as below.</p>


 
<p></p>


<b>Figure 2. Common arrangements for MOSFET switching.</b>
<p></p>

<p>Notice that the P-MOS circuit is essentially just an N-MOS flipped vertically (even the Source and Drain connections).</p>

<p>If using the N-MOS circuit, connecting the gate to the same voltage level as source (in this case, ground) will turn the MOSFET off, and connecting it to a voltage above V<sub>gs (threshold)</sub> will turn it on. Note that V<sub>gs (th)</sub> is the threshold at which the MOSFET will switch OFF. To achieve a fully saturated on-state, a higher voltage is needed, usually 10V, but if using a logic-level MOSFET, can be as low as 3.3V. Logic level FETs are highly recommended when interfacing with microcontrollers.</p>

<p>Now consider the P-MOS circuit. All polarities are reversed, which means to turn it off, the gate must be connected to source (V+). To turn it on, a negative V<sub>gs</sub> (relative to V<sub>s</sub>) must be supplied, usually ground. As you can see, if gate is directly connected to an MCU pin, it will have a direct connection to V+, possibly damaging the delicate circuitry inside the chip. Therefore an extra transistor is needed to supply a ground potential. Also, the maximum limit for V<sub>gs</sub> is usually about 20V, so switching a load higher than this can damage the MOSFET.</p>

<h2>Driving A Motor</h2>

<p>If these two sub-circuits are combined, the load can be connected to either V+ or Ground, and this configuration is called a half-bridge. Brushed DC motors can be connected to two half-bridges, and the direction of current through the motor can be reversed. This circuit is called a H-bridge, due to it's shape resembling the letter 'H'.</p>



<p></p>


<b>Figure 3. H-Bridge circuit representation.</b>
<p></p>

<p>If either the high or low MOSFETs (or even both) are supplied with a PWM signal, the average voltage supplied to the motor can be varied, resulting in varying motor speed. This is the basic principle of an ESC power stage.</p>

WARNING: If both high and low MOSFETs are activated at the same time, the power source will be shorted to ground causing massive shoot-through current. Depending on how long this lasts, the MOSFETs can get extremely hot and possibly explode.

<p>A brushless ESC uses the same principles, and applyies is to a 3-phase system. The direction of the motor is determined by commutation order rather than a simple on/off scenario. The basic 3-phase half-bridge structure is shown below:</p>


http://dl.dropbox.com/u/6783818/Brushless/figures/powerstage.PNG
<p></p>

<p>
<b>Figure 4. Three parallel half-bridges, used to drive a brushless motor.</b>https://code.google.com/p/qut-brushless-controller/wiki/references'&gt; <sup>[1]</sup></p></markdown-widget>
        </div>

<div ng-if="!wikiCtrl.error" class="maia-col-10 ng-scope">
          <hr>

<h1>Basic Motor Theory</h1>

<p>Brushed DC motors have seen extensive use since their invention in the early 19th century. They are cheap and easy to use, only needing a voltage source to operate. They work by changing the polarity of the rotor's electromagnets (commutating) at precisely the right time to achieve the most amount of torque and efficiency. Conductive "brushes" make constant contact with the rotor, which produce sparks, noise (both electrical and audible), and a considerable friction force, reducing efficiency.</p>

<p>A solution to this is moving the electromagnets to the stator, and removing the brushes completely. This makes motor design much simpler, but shifts the task of commutation to complicated digital circuits. Below is a table summarising the main differences between the two types of DC motors:</p>

<p>| <strong>Brushed</strong> | <strong>Brushless</strong> |
|:------------|:--------------|
| Cheap       | High efficiency |
| Easy to operate and control | High power to weight ratio |
| Full torque from zero RPM | More suited to constant operation |
|             | Extended service life (low maintenance) |</p>

<p>Brushless DC motors have gained enormous popularity in recent years in the remote control aircraft industry. Their high efficiency and power-to-weight ratio make them top candidates for limited battery life, small-scale aircraft. One disadvantage is that operation at sub-1000 RPM is almost impossible without the use all extra hall-effect sensors, especially when a load is present. It is also hard to provide 100% torque at motor startup, as the rotor position is unknown. For these reasons, they aren't as popular in stop-start applications like RC cars. This project focuses on the sensorless type of motor (i.e. no hall sensors).</p>

<h2>Brushless: How It Works</h2>

<p>A basic understanding of electromagnets and how a simple brushed DC motor works is assumed knowledge. If you would like a refresher, there are plenty of online resources available (e.g. <a href="http://pcbheaven.com/wikipages/How_DC_Motors_Work/">http://pcbheaven.com/wikipages/How_DC_Motors_Work/</a>).</p>

<p>A brushless motor works on exactly the same basic theory, the only difference is how commutation is achieved. A brushless motor will have 3 leads, and 3 Y-connected coil circuits on the stator, as seen below, right. It is essentially a 3-phase, permanent magnet synchronous AC motor, but the alternating current is produced from a DC power source using an inverter.</p>


http://dl.dropbox.com/u/6783818/Brushless/figures/simple_brushless.PNG
<p></p>


<b>Figure 1. Graphical representation of a Y-connected brushless motor.</b> <sup>[1]</sup>**<p></p>**

Many motor variations exist, but the coils are always in multiples of 3, and the permanent magnets (poles) in multiples of 2. A common configuration is 12 coils and 14 poles, as can be seen in the picture on the [home page](home.md). A large number of poles and coils results in larger torque, and a smoother torque curve.

By energising 2 wires at a time, the polarity of the coils can be chosen. As can be seen in the figure (right) above, there are 6 possible energised states, and stepping through these in the correct order will cause the motor to turn. As with a typical brushed motor, if the commutation occurs at precisely the right time, torque is maximised and the motor will accelerate until an equilibrium speed is reached, which depends on applied voltage and load torque. Due to [Faraday's Law of Induction](http://en.wikipedia.org/wiki/Faraday's_law_of_induction), the spinning magnets inside the motor induce a current in the coils which opposes the applied voltage, called the back electromotive force (back-EMF). This voltage determines the natural equilibrium speed given a certain applied voltage and load.

The goal of a brushless ESC is to find this equilibrium speed, and commutate the motor in the most efficient way possible. It must also automatically adjust to changes in load and voltage as fast as possible to maintain maximum torque. If commutation is too slow, the rotor will reach the next commutation point earlier than expected, resulting in a jittery stop-start operation, and increased current draw (no movement = no back-EMF). If the commutation is too fast, the rotor will not be able to keep up with the electrical rotation of the stator, and will loose sync and stall completely.

Without sensors, the only available feedback from the motor is the voltage on each motor wire. Figure 2 below shows the waveform of each wire during operation.


http://dl.dropbox.com/u/6783818/Brushless/figures/phaseabc.PNG
<p></p>


<b>Figure 2. Phase A, B and C waveforms during operation</b>
<p></p>

<p>These waveforms are fed through voltage divider circuits to make them safe for the microcontroller to read. Figure 3 shows only phase A, with accompanying highside and lowside mosfet logic signals. Notice only the lowside MOSFETs are switched using PWM.</p>


http://dl.dropbox.com/u/6783818/Brushless/figures/phasea.PNG
<p></p>


<b>Figure 2. Phase A waveform, with accompanying MOSFET logic</b>
<p></p>

<p>The phase is "floating" when neither of it's MOSFETs are switched on, and this is when the rotor position can be sensed. See Knowing When To Commutate.</p></markdown-widget>
        </div>

<div ng-if="!wikiCtrl.error" class="maia-col-10 ng-scope">
          <hr>


<h1>Knowing When To Commutate</h1>

<p>So...how are we supposed to know when to commutate if we don't know where the rotor is, and we don't have any sensors? This is the most crucial (and complicated) aspect of a brushless ESC. As stated in Motor Theory, the motor produces back-EMF during operation, caused by the magnets moving past the coils inside the motor. The magnitude (and polarity) of the back-EMF on each of the 3 wires is directly related to the position of the magnets relative to the coils. Because only 2 wires are energised at any one time, the back-EMF voltage can be seen on the 3rd undriven (floating) phase. The back-EMF is a sinusoidal voltage, with reference to the center point of the Y-connected motor. Half-way through the optimal commutation period, the back-EMF on the undriven phase is equal to zero, or half the supply voltage of the motor (the two driven coils act as a voltage divider, assuming equal resistance in the motor windings). This is called the "Zero-Crossing Point", as it is the point where the back-EMF on the undriven phase is zero.</p>

<h2>Rotor Position Detection</h2>

<p>The center point of the motor is often not provided, but it can be contructed using resistors in parallel connected to each phase, often referred to as the "virtual neutral point" (VNP). This virtual neutral point is simply an average of all 3 voltages present on each motor wire. Below is an oscilloscope waveform showing the voltage on phase A (top), and the voltage of the VNP (bottom).</p>



<p></p>


<b>Figure 2. Phase A (top) and the virtual neutral point (bottom).</b>
<p></p>

<p>As you can see, there is a lot of switching noise from PWM. This noise makes the task of detecting the correct zero crossing point even harder. These two waveforms are directed to a comparator, which gives a digital output (0 or 1) depending on which voltage is higher. Combining the two waveforms using an oscilloscope maths function reveals the input to this comparator, as shown below.</p>



<p></p>


<b>Figure 3. Using a maths function to combine the two waveforms in figure 2.</b>
<p></p>

<p>This may still look a bit messy, but this waveform will only be sensed during the floating phase, and the slope is mostly straight. By importing the captured values into MATLAB, the output can be changed to 1 when above zero or 0 when below zero, which simulates the comparator output as seen by the microcontroller. The following image is the resulting waveform, zoomed in to show one commutation period.</p>



<p></p>


<b>Figure 4. Virtual neutral voltagecompared with floating phase voltage.</b>
<p></p>

<p>The spikes from PWM are very unpredictable, and can sometimes happen before the actual zero crossing event, so the comparator output must be digitally filtered to reconstruct the real zero crossing point as accurately as possible. The implementation of this comparator method is shown below, using an abstract circuit diagram.</p>


http://dl.dropbox.com/u/6783818/Brushless/figures/virtualneutral.PNG
<p></p>


<b>Figure 5. Virtual neutral voltagecompared with floating phase voltage.</b>
<p></p>

<p>The total commutation cycle encompasses 360 electrical degrees and is broken up into 6 steps, so one commutation period is 60 electrical degrees. At the time of commutation, one of the driven wires is swapped with the floating phase, so each wire is energised for 120 electrical degrees, or 2 commutation periods, as is seen in the figure below.</p>


http://dl.dropbox.com/u/6783818/Brushless/figures/bemf%26driving.PNG
<p></p>


<b>Figure 3. Six step commutation process and back-EMF waveforms.</b>
<p></p>

<p>Successful and accurate detection of the zero crossing point results in smooth, efficient operation of the motor.</p></markdown-widget>
        </div>


<div ng-if="!wikiCtrl.error" class="maia-col-10 ng-scope">
          <hr>
<h1>Required Tools And Equipment</h1>

<p>There are a certain number of items you will need to build and program your ESC:</p>

<h2>Reprogramming A Commercial ESC</h2>

<p>If taking this approach, all of the circuits and wires will be built for you. You only really need a programmer, but analysis tools will help with debugging.</p>

<p><em><strong>Required</strong></em>
  * AVR Programmer. <a href="http://search.digikey.com/us/en/products/ATAVRISP2/ATAVRISP2-ND/898891">Digikey</a>, <a href="https://www.adafruit.com/products/46">Adafruit</a>.
  * Some way to provide input, either a servo tester (<a href="http://www.hobbyking.com/hobbyking/store/__470__189__Servos_and_parts-Servo_Tester.html">Hobbyking</a> has a few), or another circuit providing servo pulses (e.g. an arduino).
  * Power source. Commercial ESCs usually require 6-12V.</p>

<p><em><strong>Optional</strong></em>
  * Multimeter
  * Oscilloscope (4 channels are nice, but 2 channels will be plenty).
  * Soldering iron, just in case.</p>

<h2>Building An ESC From Scratch</h2>

<p>This option will give you a lot more customisation and make the debugging process a lot easier.</p>

<p><em><strong>Required</strong></em>
  * AVR Programmer. <a href="http://search.digikey.com/us/en/products/ATAVRISP2/ATAVRISP2-ND/898891">Digikey</a>, <a href="https://www.adafruit.com/products/46">Adafruit</a>.
  * Input. Very customisable, can use standard RC servo pulses, I2C, or serial. Will need another microcontroller to send the input signal.
  * Power source. Depends on the motor you will be driving.
  * PCB Fabrication tools. This ESC will work on a breadboard, but high current draw from a large motor will burn out the narrow tracks, so it is advisable to use at least through hole components on stripboard for permanent use. Board design and construction is not covered in this wiki.</p>

<p><em><strong>Optional (But Recommended)</strong></em>
  * Multimeter.
  * Oscilloscope (4 channels are nice, but 2 channels will be plenty).
  * MAX232 chip and a serial cable, to get debug information from the computer.</p></markdown-widget>
        </div>

<div ng-if="!wikiCtrl.error" class="maia-col-10 ng-scope">
          <hr>

<h1>Hardware</h1>

<p>This section will cover component selection, implementation, outline necessary sections of the circuit, and a brief section on safety. If using a commercial ESC, this section is not crucial, but it can help to understand the electrical circuits present on the board.</p></markdown-widget>
        </div>




<div ng-if="!wikiCtrl.error" class="maia-col-10 ng-scope">
          <hr>

<h1>Circuit Elements</h1>

<p>An ESC is made up of smaller sub-circuits all working together to complete it's tasks. Some of these are optional, and the overall circuit can be broken down into a modular design. This section is of most use to someone building their own ESC rather than reprogramming a current model.</p>

<p>To skip to the example circuit, <strong>click here</strong>.</p>

<h2>Required</h2>

<p>An ESC requires these to function. They are not optional.</p>

<h3>Power Supply</h3>

<p>The power supply provides power for running the motor, and is also regulated down to a level appropriate for logic (3.3V or 5V). If using an Atmega8 chip, the very popular 7805 power regulator can be used. It is advisable to place a large capacitor across the power supply lines to smooth any voltage drops caused by motor operation. Anything in the range of 330uF to 1000uF should do. A smaller 0.1uF capacitor should be placed as close to the MCU Vcc pin as possible. A sample circuit is shown below (put the large capacitor in place of the 0.33uF one)</p>



<p></p>


<b>Figure 1. Simple 7805 circuit.</b>
<p></p>

<h3>Microcontroller (MCU)</h3>

<p>This sub-circuit will contain the MCU itself, an oscillator (recommended) with accompanying capacitors, and ISP headers of some form. You should mark pin 1 on your header for correct orientation. All relevant inputs and outputs will connect to the microcontroller, which will be covered later.</p>



<p></p>


<b>Figure 2. AVR ISP header layout. The 6-pin (a) variant is the most modern.</b>
<p></p>

<h3>Speed Reference Input</h3>

<p>The input signal can come in multiple forms (RC pulse, I<sup>2</sup>C, serial). The easiest is to use another MCU which reads a potentiometer, and adjusts it's output accordingly. This will not be covered in this wiki.</p>

<h3>Power Delivery Stage</h3>

<p>This module contains the MOSFETs and necessary MOSFET driving circuitry to interface with MCU logic level voltage. There will be 3 identical power stages, one for each phase (A, B, and C). More information here.</p>

<h3>Back-EMF Conditioning</h3>

<p>The voltage coming from the motor will be as high as the power supply voltage (sometimes higher due to inductive spikes). This sub-circuit reduces that voltage down to a safe level to feed into the MCU, and also contructs the virtual neutral voltage of the motor for use with the MCU's internal comparator. This module is also mirrored 3 times, once for each phase. An example is shown below. Common resistor values for a 6-12V power supply are <code>R1 &amp; R3</code> = 47k, <code>R2</code> = 10k.</p>



<p></p>


<b>Figure 3. Back-EMF conditioning circuit.</b>
<p></p>

<h2>Optional</h2>

<p>These modules are not required for successful operation, but can be included for debugging and systems monitoring.</p>

<h3>Serial Debugging</h3>

<p>To debug the ESC via serial, a chip like a MAX232 is needed. This converts the 5V MCU logic to the appropriate levels (-12V -&gt; 12V) for the RS232 protocol. An RS232 to USB cable can be bought online for a few dollars. The MAX232 requires four 1uF capacitors for level shifting. Refer to datasheet for circuit diagram.</p>

<h3>Systems Diagnostics</h3>

<p>If the ESC is to be used in an expensive autonomous vehicle, it would be wise to install extra circuits to monitor things like temperature (a thermistor), current (current sense resistor), and voltage (simple voltage divider). These will need the extra ADC units which are only available on the smaller SMD Atmega8 chips.</p>

<h2>Example Circuit</h2>

<p>An example fuctioning circuit will look something like <a href="http://dl.dropbox.com/u/6783818/Brushless/schematics/complete.png">this</a>. This circuit leaves out some important aspects to save clutter, these include:
  * 5V regulator
  * 330uF to 1000uF smoothing cap from V+ to gnd
  * AVR ISP header
  * Serial communications (MAX232)
It is assumed you will have to knowledge to correctly connect these extras. Also note, the power stage is one of many possible configurations. See Driving The MOSFETs for more details.</p></markdown-widget>
        </div>




<div ng-if="!wikiCtrl.error" class="maia-col-10 ng-scope">
          <hr>

<h1>Driving The MOSFETs</h1>

<strong>CAUTION: Presented below are an active-low circuit for both high- and low-side switches. These cannot be used in conjunction with each other, because when no MCU high output is present to turn them off, both MOSFETs will be on at the same time, causing a short circuit in the power supply, and destroying both MOSFETs.</strong>

<p>To get the best possible efficiency from an ESC, the MOSFETs must be properly driven to ensure a fast on/off transition, and reduce waste current. Several schemes exist to accomplish this, and are listed below in order of descending efficiency. All 3 phases require a high-side and low-side MOSFET, which means a minimum of 6. The circuits shown below only show the requirements for one phase, and must be copied for all 3 phases. MOSFETs can be placed in parallel to increase current capability, but this is only recommended when using a MOSFET driver.</p>

<h2>High and Low: Dedicated MOSFET Driver</h2>

<p><em><strong>Advantages</strong>
  * Provides the fastest possible switching time.
  * Allows the use of high-side N-channel MOSFETs.
  * Internal low-voltage cut-off (Impossible to under-drive the mosfets, which can damage them).
  * Can handle huge MOSFET supply voltages.
  * Easy to use. Set and forget.</em></p>

<p><em><strong>Disadvantages</strong>
  * Expensive.
  * Take up more space, especially on small-scale SMD boards.</em></p>

<p>Using a dedicated MOSFET driver is the easiest, but also most expensive solution. For a beginner who is worried about the technicalities of driving a MOSFET, using a driver is the best solution. When using a supply voltage above 15V, it is highly recommended to use a MOSFET driver, as most MOSFETs have a V<sub>gs</sub> limit of about 20V. An example circuit using the IR2101 is shown.</p>



<p></p>


<b>Figure 1. An example IR2101 circuit for one phase.</b>
<p></p>

<p>V+ can be anything up to 600V, but the provided Vcc must be between 10-20V. This is not a problem if the power supply is in that range, but if not, it must be provided via a voltage regulator or voltage doubler.</p>

<h2>Low-Side MOSFET</h2>

<p>The circuits following will show only low-side driving schemes, with place holder high-side circuits. Each circuit must be copied for all 3 phases. Only N-channel MOSFETs can be used on the low-side switch.</p>

<h3>Logic Level MOSFETs</h3>

<p><em><strong>Advantages</strong>
  * Very simple circuit.
  * Easy to drive, direct connection to MCU.</em></p>

<p><em><strong>Disadvantages</strong>
  * Not as fast as a MOSFET driver.</em></p>

<p>If not using a MOSFET driver, it is highly recommended to use logic level FETs. These have a much lower gate drive requirement, and can be efficiently driven from MCU logic. If you are not sure if a MOSFET is logic level, check the datasheet for V<sub>gs (th)</sub>, it should be between 1 to 3 volts. An example logic level FET circuit is shown below.</p>



<p></p>


<b>Figure 2. An example low-side logic-level MOSFET circuit.</b>
<p></p>

<h3>Regular MOSFETs</h3>

<p><em><strong>Advantages</strong>
  * Sometimes cheaper and more available than logic-level MOSFETs.</em></p>

<p><em><strong>Disadvantages</strong>
  * High gate drive voltage required.
  * Active-low. MCU logic is reversed.
  * Drains current from power source to turn the FET off.
  * Slowest low-side driving scheme.</em></p>

<p>Regular MOSFETs require a higher V<sub>gs</sub> to fully saturate, usually about 10V. They can be recognised by their V<sub>gs (th)</sub> value, which is in the range of 2 to 4 volts, and also by looking at the V<sub>ds</sub> vs. I<sub>d</sub> graph. If it does not show a curve for a low V<sub>gs</sub>, e.g. 3.3V, then it is probably a regular FET and needs 10-20V V<sub>gs</sub> to fully saturate. You should only use these types of FETs if you can provide 10-20V to drive them, and even if you can, they will be less efficient than logic level FETs due to the nature of the switching circuit. An example circuit is provided.</p>



<p></p>


<b>Figure 3. An example low-side regular MOSFET circuit.</b>
<p></p>

<p>The reason two 470Ω resistors are used is to balance the gate charge and discharge current, and also minimise short-to-ground current when the transistor is conducting. The can be exchanged for one resistor from E to gnd, but the MOSFET will turn off slower.</p>

<h2>High-Side MOSFET</h2>

<p>The circuits following will show only high-side driving schemes, with place holder low-side circuits. Each circuit must be copied for all 3 phases. Using logic-level devices is not as important for high-side FETs, but the power supply must be sufficient to drive the V<sub>gs</sub> to a suitable level. e.g. if V+ is less than 10V, logic-level FETs should be used.</p>

<h3>P-Channel</h3>

<p><em><strong>Advantages</strong>
  * Simple circuit, easy to drive</em></p>

<p><em><strong>Disadvantages</strong>
  * P-MOS devices are much less popular than N-MOS, and hence more expensive.
  * It is very difficult to find P- and N-MOS devices with the same voltage and current ratings.
  * Drains current while in the on state.</em></p>

<p>P-MOS are just like N-MOS with reversed polarity. Be careful when connecting the device, do not mix up source and drain. This is a popular choice if not using a MOSFET driver. Below is a recommended circuit diagram. The two 470Ω resistors can be substituted for a single resistor (in the upper position) for simplicity. Lower resistor values will reduce turn-on time, but also increase current draw while the MOSFET is conducting. Since the MOSFET is only conducting for 2/6 of the commutation stages, average current draw will be 1/3 of calculated value. Times by 3 (one for each phase), means average current draw for all 3 phases will be V/R. Adjust depending on preference.</p>



<p></p>


<b>Figure 4. An example high-side P-channel circuit.</b>
<p></p>

<h3>N-Channel</h3>

<p><em><strong>Advantages</strong>
  * Less parts count.
  * Low and high -side switches can have matching ratings.</em></p>

<p><em><strong>Disadvantages</strong>
  * Requires a bootstrapping circuit to work.
  * Active-low. MCU logic is reversed.
  * Cannot be used with 100% PWM (redundant in ESC applications, the MOSFETs are always switching).</em></p>

<p>Usually, N-MOS devices can not be used in a high-side switching application. To saturate the device, V<sub>gs</sub> must be above V<sub>s</sub>. In a high-side orientation, when the MOSFET begins to conduct, V<sub>s</sub> will rise to a voltage very close to V<sub>d</sub> (the supply voltage). If you are supplying the same voltage, or even worse; a 5V logic voltage to the gate; absolutely nothing will happen (voltage between source and gate is 0). To switch on the MOSFET, a voltage ABOVE the supply is required. It is quite impractical to have another voltage supply simply to drive the MOSFETs, so a bootstrapping circuit is utilised.</p>

<p>The main principle behind bootstrapping is that voltage is stored in a capacitor, and then used as a floating supply to essentially double the supply voltage. Once the gate capacitance is charged, the capacitor will slowly discharge through the resistors to ground, causing the MOSFET to turn off, but this should not be a problem in an ESC, where the MOSFET is on for a maximum of about 10 microseconds during low RPMs. If a more in-depth discussion of boot-strapping is desired, please leave a comment. Here is a sample circuit. Note it is active-low logic. The capacitor should be in the range 4.7uF to 10uF. As discussed above, the 470Ω resistors can be scaled down to reduce lag time, but will drain more average current than a P-MOS configuration (current is flowing during off-time rather than on-time).</p>



<p></p>


<b>Figure 5. An example high-side N-channel circuit.</b>
<p></p></markdown-widget>
        </div>






<div ng-if="!wikiCtrl.error" class="maia-col-10 ng-scope">
          <hr>

<h1>Safety Issues</h1>

<p>The safety issues listed below are not so much human safety, as the voltages involved are usually quite low, and direct current, but more to protect your components from an early death.</p>

<ul>
<li>Batteries have a very low equivalent series resistance (ESR) which means they are capable of high current. This means if you accidentally make a short to ground, you will know about it, and something will go boom. Triple check all connections before powering up your system, and be careful of loose wires.</li>
<li>Microcontrollers require 3.3 to 5 volts for a reason. Be careful with high voltages around delicate logic level circuits, they will always come out second best.</li>
<li>Incorrectly driving a MOSFET, or switching it at a very high frequency, can result in it operating in the linear region for longer than it should, which will increase power dissipation, causing it to heat up. MOSFETs can handle a certain amount of heat, but doing this for too long or too hot will destroy the MOSFET. If your MOSFETs feel hot to the touch when they probably shouldn't, stop operation immediately and find the cause of the problem.</li>
<li>It is possible to turn on both high and low MOSFETs through software. This is very bad, and will blow something up. A solution to this is to check if the low-side is on before switching on the high-side, and visa versa.</li>
<li>Never push a motor higher than it is designed to go. It may get very hot and damage the internal coils, or even mechanically fail and become a hazard. Make sure all props and attachments are securely fixed before running a motor.</li>
</ul></markdown-widget>
        </div>











<div ng-if="!wikiCtrl.error" class="maia-col-10 ng-scope">
          <hr>

<h1>Software</h1>

<p>This section covers software programming, setup, and initialisation. It is assumed that the user has basic AVR programming knowledge. If not, it is highly recommended to search for some beginner tutorials before undertaking a brushless ESC, it is quite a complex task.</p></markdown-widget>
        </div>









<div ng-if="!wikiCtrl.error" class="maia-col-10 ng-scope">
          <hr>

<h1>Programming the MCU</h1>

<p>To compile the code, you will need an avr-gcc compiler on your computer (for Windows, see <a href="http://winavr.sourceforge.net/">WinAVR</a>). In a console, navigate to the project folder which contains main.c and type "<code>make all</code>". The hex file will be compiled into the current folder. Load the hex file onto the AVR using avrdude (comes with WinAVR), or configuring your avrdude settings inside the Makefile for your programmer and chip, then typing "<code>make program</code>".</p>

<p>As there are plenty of online resources covering avr-gcc coding, compiling and programming, it is not going to be covered in detail here.</p></markdown-widget>
        </div>












<div ng-if="!wikiCtrl.error" class="maia-col-10 ng-scope">
          <hr>

<h1>Pin Definitions</h1>

<p>Setting the correct pin definitions is very important, so you will want to check them multiple times to make sure they are correct. Once you are certain, you will not need to change them again unless you rearrange the pins for some reason. If you followed the example circuit, you won't have to change much, but you should still double check that everything matches up.</p>

<p>If you are reprogramming a commercial ESC, you will need to figure out the pins yourself. The order of the phases (A,B,C) is not important, but you must match the resistor feedback circuits with it's respective phase (i.e. phase A MOSFETs feed into ADC_A). The easiest way to find these out is to figure out the MOSFET driving scheme in use, then trace the connections using a multimeter continuity function (it makes a sound when the leads are making a connection).</p>

<p>Simply make a copy a file that looks like "<code>/code/config/BLDC_pindefs_*ESC-NAME*.h</code>", replace the ESC name with your unique ESC name, and fill out the pin definitions inside. You will then need to edit the "<code>/code/config/BLDC_config.h</code>" file to include your new pindef file (Do NOT include the old one as well, it will use whichever appears first).</p></markdown-widget>
        </div>













<div ng-if="!wikiCtrl.error" class="maia-col-10 ng-scope">
          <hr>

<h1>Motor Startup Tuning</h1>

<p>Motors will behave differently depending on their size. Larger motors will have more inertia and require a different starting sequence. Follow the instructions below to tune the ESC for your motor:</p>

<ol>
<li>In the config folder, copy one of the "<code>motor.h</code>" files, and give it an easy to remember name, e.g. the model number of the motor.</li>
<li>Change <code>STARTUP_LOCK_PWM</code> to 0.1*PWM_TOP, <code>STARTUP_RLOCK_LOOPS</code> to 30, and <code>STARTUP_RLOCK</code> to 100. If you attempt to run the motor, it will run like a stepper motor for a short while. If the motor struggles or is slow, keep raising the PWM until the transition between steps is smooth (but not bouncing or too forceful).</li>
<li>If the motor takes a while to settle between steps, even with a low PWM, increase the lock wait time with <code>STARTUP_RLOCK</code>.</li>
<li>Put <code>STARTUP_RLOCK_LOOPS</code> back to about 3.</li>
<li>The "TICKS" settings are unsigned 16-bit values (0 to 65535). To begin with, set <code>STARTUP_TICKS_BEGIN</code> and <code>STARTUP_DURATION</code> to a large value, like 65000.</li>
<li>Set <code>STARTUP_TICKS_END</code> between 10000 and 20000, find a value which gives a reliable start every time.</li>
<li>First, reduce <code>STARTUP_TICKS_BEGIN</code>, then <code>STARTUP_DURATION</code> to the lowest values possible while still maintaining a reliable startup.</li>
<li>You should not need to change <code>STARTUP_STABILISE</code>, but experimenting with it cannot hurt.</li>
</ol>

<p>Once familiar, this process should not take more than a few minutes for each motor. A new startup sequence is under development which should eliminate the need to tune for each motor.</p></markdown-widget>
        </div>
















<div ng-if="!wikiCtrl.error" class="maia-col-10 ng-scope">
          <hr>

<h1>References</h1>

<ol>
<li><a href="http://www.microchip.com/stellent/idcplg?IdcService=SS_GET_PAGE&amp;nodeId=1824&amp;appnote=en012037">http://www.microchip.com/stellent/idcplg?IdcService=SS_GET_PAGE&amp;nodeId=1824&amp;appnote=en012037</a> Brown, W. (2002, October 12). Brushless DC Motor Control Made Easy. Retrieved August 2011, from Microchip.</li>
</ol></markdown-widget>
        </div>