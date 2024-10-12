
## 1-bit music generators 

The main difference between a PC and our speaker is that a PC can use a programmable interval timer to drive the speaker, while our speaker is driven directly by the CPU via one transistor. This means that our CPU is more busy than a PC's CPU in order to produce sound. In order to get accurate sound, you have to sacrifice time from your main program to fit in your exact speaker clicks. Stage 1 uses a 50-percent duty cycle, which produces simple sounds with very narrow rectangular waves. As the duty cycle approaches 0% (or 100%), the harmonic components are more evenly distributed, without the fundamental one strongly dominating. This means that a long tail of harmonic components are lost beyond human hearing ability, and beyond hardware frequency response, so relatively less of the specific sound can be heard. The simple assembly program a.z80 allows the user to modulate the frequency of a continuous sound by pressing the left and right arrow keys, and to modulate the duty cycle by pressing the A and Z keys. The sound of a rectangular wave with a very low duty cycle is very different from that of a square wave. The fundamental harmonic is less and less dominant as the pulse width gets thinner.

When one square is 50µs wide, so the leaning slope of the wave is somewhere around 10µs wide. That's 1/100,000 of a second. This means that the width of the pulse is only 1/100,000th of a second. This is incredibly fast, and explains why the pulse looks more like a triangle than a rectangle. The reason the pulse looks more like a triangle at higher frequencies is because the width of the pulse is so small compared to the wavelength of the sound that it starts to distort the shape of the pulse.

## Polyphony
There are additional methods for generating polyphonic sounds using rectangular wave trains. One approach is to utilize pulse interleaving, where high and low states are rapidly switched between in such a way that the speaker cone does not fully extend or collapse. This allows for the creation of one or more intermediate states, effectively representing a complex summation of sine waves as a "stepped" rectangular wave. By employing enough intermediate states, polyphony can be achieved, giving the impression of multiple melodies playing simultaneously.

Another method involves employing fast arpeggios. By playing notes in rapid succession, our brain can be tricked into perceiving them as being played simultaneously, even though they are actually being played one after the other. This creates the illusion of polyphony, as if multiple notes are being played at the same time.

Both of these methods exploit the limitations of our perception to create the impression of polyphonic sounds using rectangular wave trains.


`poly.c code, we define the sample rate, amplitude, frequencies of the two tones (440Hz and 660Hz), and the interleaving ratio. The `generatePolyphonicSound` function generates the polyphonic sound by iterating over the samples and calculating the amplitude based on the interleaving method. The resulting waveform is written to the standard output.

The `main` function sets the duration of the polyphonic sound and calls the `generatePolyphonicSound` function. You can modify the parameters and experiment with different frequencies, durations, and interleaving ratios to create different polyphonic sounds using the pulse interleaving method. Here's an example of C code that demonstrates the pulse interleaving method for generating polyphonic sounds using rectangular wave trains:

/////////////

---

### Polyphonic Sound Generator

```
// mint 2.0
// Constants
44100 r!  // Sample rate
32767 a!  // Amplitude
440 f1!   // Frequency 1
660 f2!   // Frequency 2
5000 d!   // Duration in milliseconds

// Variables
0 p1!     // Phase 1
0 p2!     // Phase 2
0 s!      // Sample

// Calculate phase increments (simplified)
f1 r / i1!
f2 r / i2!

// Generate sound
:G
  d r 1000 / * (  // Loop for duration in samples
    // Generate sample for frequency 1
    p1 a * 32767 / s!
    
    // Add sample for frequency 2
    p2 a * 32767 / s + s!

    // Output sample to I/O port #F801
    s #F801 /O

    // Update phases with modulo 2π (approximated as 628)
    p1 i1 + 628 % p1!
    p2 i2 + 628 % p2!
  )
;

// Main program
:M
  `Generating polyphonic sound...` S /N
  G
  `Sound generation complete.` S /N
;

// Run the program
M
```

---
### **How It Works: Polyphonic Sound Generator in MINT**

This **MINT code** creates a **polyphonic sound** by generating two sine waves of different frequencies (440 Hz and 660 Hz) and mixing them together. The combined wave samples are output to an **I/O port** (#F801), where they can be processed by an external sound device (like a DAC or speaker system). Below is a detailed step-by-step explanation of how the code operates.

---

### **Step-by-Step Breakdown**

#### 1. **Constants and Initialization**
```mint
44100 r!  // Sample rate: 44.1 kHz, standard for audio
32767 a!  // Amplitude: Maximum value for 16-bit audio
440 f1!   // Frequency 1: 440 Hz (A4 note)
660 f2!   // Frequency 2: 660 Hz (E5 note)
5000 d!   // Duration: 5000 milliseconds (5 seconds)
```
- **Sample Rate (44.1 kHz)**: Determines how many samples are generated per second.
- **Amplitude (32767)**: Defines the maximum volume for 16-bit audio output.
- **Frequencies**: Two tones are generated—**440 Hz** (A4) and **660 Hz** (E5).
- **Duration**: The sound will play for **5 seconds**.

#### 2. **Variables and Phase Increments**
```mint
0 p1!     // Phase for Frequency 1
0 p2!     // Phase for Frequency 2
0 s!      // Current audio sample value

// Calculate phase increments (simplified)
f1 r / i1!
f2 r / i2!
```
- **Phase Variables (`p1`, `p2`)**: Store the current position in the sine wave for each frequency.
- **Phase Increments (`i1`, `i2`)**: Determine how fast each frequency advances per sample.
    - For example, with `440 Hz`, the phase increment is \( 440 / 44100 \), which ensures the wave completes one full cycle every 100 samples.

#### 3. **Sound Generation Loop (`G`)**
```mint
:G
  d r 1000 / * (  // Loop for the total number of samples
    // Generate sample for Frequency 1
    p1 a * 32767 / s!

    // Add sample for Frequency 2
    p2 a * 32767 / s + s!

    // Output sample to I/O port
    s #F801 /O

    // Update phases with modulo 2π (approximated as 628)
    p1 i1 + 628 % p1!
    p2 i2 + 628 % p2!
  )
;
```
- **Duration Calculation**:  
   - `d r 1000 / *` calculates the **total number of samples** needed for the 5-second sound (e.g., \(5 \times 44100 = 220500\) samples).
   
- **Sample Generation**:  
   - **Frequency 1's sample**: `p1 a * 32767 / s!` generates the sample value for the first frequency.
   - **Adding Frequency 2's sample**: `p2 a * 32767 / s + s!` adds the second frequency's contribution to the same sample.

- **Output Sample**:  
   - Each generated sample is sent to the **I/O port (#F801)** for playback via the command `s #F801 /O`.

- **Phase Update**:  
   - The phases (`p1` and `p2`) are advanced by their respective increments and wrapped around using **modulo 628** to simulate the **2π cycle** of a sine wave.

#### 4. **Main Program and Execution (`M`)**
```mint
:M
  `Generating polyphonic sound...` S /N
  G
  `Sound generation complete.` S /N
;
```
- The **main function (`M`)** outputs a status message before and after running the sound generation loop (`G`).

#### 5. **Program Execution**
```mint
// Run the program
M
```
- **Calling `M`** starts the sound generation process and outputs the generated samples to the **I/O port** for playback.

---

### **How the Sound Works**
1. **Polyphonic Sound**: Two sine waves (440 Hz and 660 Hz) are generated and mixed together to create a polyphonic effect.
2. **Sample Output**: Each mixed sample is sent to the **I/O port** (`#F801`) to produce sound via an external audio device (like a DAC or speaker).
3. **Phase Handling**: The **phase wrapping** ensures that the sine waves repeat smoothly without discontinuities, producing a clean sound.

---

### **Summary**
This **MINT program** generates a 5-second polyphonic sound by combining two frequencies (440 Hz and 660 Hz) into a single audio stream. Each sample is output to **I/O port #F801** for real-time playback. The program showcases how to generate multiple tones, mix them, and control the output through I/O operations.

///////////////////



## PFM, or Pulse Frequency Modulation, 
is a modulation technique that involves altering the instantaneous frequency of individual pulses based on the current amplitude of the analog signal. In PFM, the pulse width remains constant while the frequency of the pulses is adjusted.

The modulation process in PFM is achieved by varying the time interval between successive pulses, rather than changing the width of the pulses themselves. The frequency of the pulses is modified in proportion to the amplitude of the analog signal at that particular moment.

By changing the frequency of the pulses while maintaining a constant pulse width, PFM allows for the representation of different amplitudes of the analog signal. This modulation technique is particularly useful in situations where it is desirable to keep the pulse width consistent, while dynamically adjusting the frequency to encode varying signal amplitudes. 

Here's an example `pfm.c` C code that demonstrates Pulse Frequency Modulation (PFM): In this code, we define the sample rate, carrier frequency, modulation factor, and amplitude of the PFM signal. The generatePFMSignal function generates the PFM signal by iterating over the samples and calculating the frequency, period, and width of the pulses based on the modulation factor and the current amplitude of the analog signal. The resulting waveform is written to the standard output.

The main function sets the duration of the PFM signal and calls the generatePFMSignal function. You can modify the parameters and experiment with different carrier frequencies, modulation factors, durations, and amplitudes to create different PFM signals.


## PWM, or Pulse Width Modulation, 
is a modulation technique that involves maintaining a constant frequency of pulses while modulating their width. In PWM, the duration or width of the pulses is adjusted according to the amplitude of the analog signal being encoded.

In PWM, the frequency of the pulses remains fixed, meaning that the time interval between successive pulses remains consistent. However, the width of each pulse is modulated based on the instantaneous amplitude of the analog signal. Higher amplitudes result in wider pulses, while lower amplitudes correspond to narrower pulses.

By varying the pulse width while keeping the frequency constant, PWM allows for the representation of different signal amplitudes. This modulation technique is commonly used in various applications, such as controlling the speed of motors, regulating the intensity of LED lights, and audio signal synthesis.

If you don't have a dedicated PWM circuit and need to simulate PWM using a single port on a microcontroller, you can use a software-based approach called software PWM. Here's an example of C code that demonstrates software `PWM.c` In this code, the `setupPWM` function sets the PWM output pin as an output. The `setPWMDutyCycle` function takes a duty cycle value ranging from 0 to 255 (adjust the divisor as needed to match your desired PWM range) and calculates the "ON" and "OFF" times based on the duty cycle.

Inside the `setPWMDutyCycle` function, the PWM output pin is toggled "ON" for the calculated "ON" time and "OFF" for the calculated "OFF" time using the `_delay_ms` function.

In the `main` function, the duty cycle is gradually increased from 0 to 255 and then decreased back to 0, simulating the PWM effect using software-based timing.

Please note that software PWM may not provide the same level of precision and accuracy as hardware PWM, but it can still be effective for simulating PWM when hardware resources are limited.

## PPM, or Pulse Position Modulation, 
is a modulation technique where the position of a pulse is varied within a constant time slot to represent different signal values. In PPM, the timing or position of the pulses is adjusted based on the amplitude or value of the analog signal being encoded.

In PPM, a fixed time slot is divided into multiple positions or intervals. The position of the pulse within the time slot is shifted based on the desired signal value. Higher amplitudes or values result in the pulse being positioned towards the beginning or earlier part of the time slot, while lower amplitudes correspond to the pulse being positioned towards the end or later part of the time slot.

By varying the position of the pulse within the fixed time slot, PPM allows for the representation of different signal values. This modulation technique is used in various applications, including data transmission, remote control systems, and wireless communication, where accurate timing and positioning of pulses are crucial for decoding the transmitted information.

## The PPM (Pin Pulse Method) 
is a technique that enables the generation of two distinct frequencies simultaneously. It achieves this by manipulating the duty cycle of two different frequencies and carefully timing their pulses. 

In PPM, the duty cycle of one frequency is significantly reduced to a level below 10%. This reduction ensures that the pulses of this frequency are very short compared to the total time interval. Simultaneously, another frequency is introduced with a similarly low duty cycle.

By employing this method, the resulting pulses of the two frequencies are unlikely to overlap on the signal timeline. Although there might be occasional collisions, they occur infrequently. Consequently, our brain perceives two separate notes playing simultaneously.

Through precise control of the duty cycles and timing of the pulses, PPM effectively creates a perceptible distinction between the two frequencies. This technique allows for the generation of unique musical tones or audio effects, enriching the auditory experience.

## The Pulse Interleaving Method (PIM) 
is an ingenious technique that takes advantage of the limitations of the medium to achieve a desired result. It operates by employing a specific high frequency that rapidly alternates between high and low states. This rapid alternation prevents the speaker cone from fully extending or collapsing. Instead, the cone remains in one or more intermediate states.

By utilizing a sufficient number of intermediate states, the PIM can represent a complex summation of sine waves as a "stepped" rectangular wave. This unique representation effectively achieves polyphony, allowing multiple tones or notes to be produced simultaneously.

In simpler terms, PIM exploits the properties of the speaker cone and manipulates a high-frequency signal in such a way that the cone doesn't move fully in or out, but rather stays partially in-between positions. By carefully controlling these intermediate positions, the technique is able to create a stepped waveform that combines various frequencies, resulting in the perception of multiple tones or notes playing at the same time. This innovative approach to audio synthesis opens up possibilities for creating richer and more complex sounds.



## Pulse Density Modulation (PDM) 
is a method of converting analog signals into binary signals. Unlike other modulation techniques such as Pulse Code Modulation (PCM) or Pulse Width Modulation (PWM), PDM does not encode specific amplitude values into individual pulses. Instead, it conveys the analog signal by adjusting the density or number of pulses.

In PDM, a digital pulse train is generated on a single digital pin, similar to how it is done in a PWM circuit. However, in PDM, the pulses undergo integration through a low-pass filter in order to reconstruct the original analog signal. This integration process converts the digital representation back into an analog signal.

Pulse Width Modulation (PWM) is a specific type of PDM where the switching frequency remains constant, and the pulses corresponding to one sample are consecutive in the digital signal. For instance, in a PWM waveform with an 8-bit resolution and a 50% voltage level, the waveform will be turned on for 128 clock cycles and then turned off for the remaining 128 cycles.

In summary, PDM is a modulation technique that represents analog signals in the digital domain by adjusting the pulse density, while PWM is a particular case of PDM that uses a fixed switching frequency and consecutive pulses for each sample.
   
 




## "square" wave doesn't really look square; 
close zoom where the "instant" switches between high and low show actual time delay, and also the switching itself is so rapid that the signal isn't reaching the fully high or the fully low state. Without modulating that base (or "carrier" or "phantom") frequency, we modulate the pulse width with such precision that the signal (and speaker) are maintained at the maximum high, minimum low, or at several levels in between. ...solution transforms digital signal (a stream of bytes in memory) to analog signal (frequency- and amplitude-modulated wave shape which, even though it isn't, can be approximated to a complex sine wave), and also that it is capable of 5-bit sampling resolution, and that the underlying switching frequency is 22kHz.

at highest zoom one can see the carrier frequency wave shaking up and down. By switching high and low states very fast, the programmer is controlling how far up or how far down the signal goes. When zoomed out, the purpose of that shaking becomes obvious: we are building a secondary wave made of small rectangular waves, and that secondary wave is already within human hearing frequency (the wave crests are 4.5ms apart which approximates to 220Hz, that is the note A3). ....able to refine their designs to achieve 5-bit resolution (32 discreet levels) at 22kHz carrier frequency. ...also can adjust more than just frequency. RT.Synth uses a wave table to provide access to 8 different voices (shapes of waves), each of which also has their ADSR envelope defined. Interestingly enough, in addition to voices mimicking instruments like acoustic piano and banjo, Michael Mahon also included voices for triangle and... square wave. Here is how RT.Synth uses square waves to generate various instruments, including square waves!

see [Electric Duet](https://github.com/SteveJustin1963/tec-Audio-Synthesizer/blob/main/docs/Electric%20Duet.pdf)
















## Ref
- https://create.arduino.cc/projecthub/projects/tags/synthesizer
- https://github.com/luisllamasbinaburo/Arduino-SyncWaveforms
- https://sol.gfxile.net/z80/ch12.html
- https://github.com/jarikomppa/speccy/
- https://www.electronics-tutorial.net/finite-state-machines/Algorithmic-State-Machines/ASM-chart-for-signal-generator/
- https://scienceprog.com/avr-dds-signal-generator-in-line-asm-explained/
- https://www.chibiakumas.com/z80/platform3.php?noui=1
- https://www.gamejournal.it/the-sound-of-1-bit-technical-constraint-as-a-driver-for-musical-creativity-on-the-48k-sinclair-zx-spectrum/
- http://forgottencomputer.com/retro/sound/#zxspectrum
- 
