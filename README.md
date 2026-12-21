# PLL-Design
Phase Lock Loop design for phase tracking in LTspice

## GHz ASIC Data Converter Reference Architecture

This repository's PLL can provide the sampling, timing, and clock-cleaning
functions for the receive and transmit paths described below. The diagram is a
system-level reference architecture; the converter cores shown here are
interfaces and signal-flow models rather than transistor-level ASIC layouts.

```mermaid
flowchart LR
    subgraph RX["Receive path"]
        RF["RF preamplifier"] --> AAF["Anti-alias filter"]
        AAF --> TIADC["Time-interleaved ADC"]
        TIADC --> CP["Channel calibration<br/>and deskew"]
        CP --> DDC["Digital downconverter"]
        DDC --> BB["Baseband output"]
    end

    subgraph TX["Transmit path"]
        DSP["Baseband / DSP input"] --> DUC["Digital upconverter"]
        DUC --> DAC["Current-steering DAC"]
        DAC --> RFILT["Reconstruction filter"]
        RFILT --> PA["RF driver / PA"]
    end

    PLL["PLL and clock distribution"] --> TIADC
    PLL --> DAC
```

### Receive path

The receive channel converts a high-speed RF or IF signal into lower-rate
baseband samples:

1. A low-noise RF preamplifier establishes receive sensitivity.
2. The anti-aliasing filter limits out-of-band energy before sampling.
3. A time-interleaved ADC array distributes successive samples across multiple
   SAR-assisted pipeline sub-ADCs. Each sub-ADC performs:
   - sample-and-hold,
   - residue amplification or SAR comparison,
   - coarse and fine quantization,
   - pipeline digitization and residue correction.
4. Clock phases from the PLL distribute evenly spaced sampling instants across
   the sub-ADC channels.
5. Digital calibration removes interchannel offset, gain, timing, and bandwidth
   mismatches.
6. The DDC selects a carrier, applies complex mixing with a numerically
   controlled oscillator (NCO), low-pass filters the result, and decimates it
   to the baseband processor data rate.

```mermaid
flowchart LR
    S["RF sample"] --> SHA["Sample and hold"]
    SHA --> PIPE["SAR-assisted pipeline"]
    PIPE --> Q["Quantized residue / code"]
    Q --> TI["Time-interleave and align"]
    TI --> CAL["Offset, gain, and timing calibration"]
    CAL --> MIX["NCO complex mixer"]
    MIX --> FIR["Channel / decimation FIR"]
    FIR --> OUT["Baseband I/Q stream"]
```

For an effective ADC array rate of **Fs**, each sub-ADC generally operates near
**Fs / N**. The design requires:

| Parameter | Typical receiver consideration |
|---|---|
| Effective resolution | End-to-end SINAD rather than sub-ADC flash resolution alone |
| Clocking | Low-jitter PLL, matched routes, and interleaved phase generation |
| Calibration | Per-channel offset/gain correction and timing-skew estimation |
| Bandwidth | Input-network, hold, filter, and sub-ADC settling design |
| Throughput | Raw-sample and calibrated-IQ streaming at defined clock cycles |

### Transmit path

The transmit channel converts low-rate complex baseband samples into a
continuous RF or IF waveform:

1. The DUC interpolates I/Q samples and applies anti-imaging filtering.
2. An NCO and complex mixer translate the signal to the desired carrier.
3. Carrier combining, gain scaling, and format conversion prepare DAC samples.
4. A current-steering DAC converts each digital code to an analog step value.
5. A reconstruction filter removes images and DAC switching artifacts.
6. The RF driver or power amplifier raises the filtered waveform to the
   required output level.

```mermaid
flowchart LR
    IQ["I/Q baseband stream"] --> INT["Interpolation filters"]
    INT --> MIX["NCO frequency upconversion"]
    MIX --> SCALE["Gain, rounding, carrier combine"]
    SCALE --> DAC["N-bit current-steering DAC"]
    DAC --> STEP["Stepped analog waveform"]
    STEP --> LPF["Analog reconstruction filter"]
    LPF --> RF["Clean RF / IF output"]
```

The transmitter architecture is generally Nyquist-zone constrained. The
reconstruction filter must suppress the DAC spectral images while retaining the
wanted Nyquist bandwidth. Static DAC linearity, current-source mismatch,
settling, clock phase noise, and current-switching feedthrough determine the
practical SFDR and ACLR.

### Streaming I/O data path

A streaming converter bridge should keep analog sample conversion and digital
packet formatting as independent pipeline stages:

```mermaid
flowchart LR
    ADC["ADC sample plane"] --> RXFIFO["Receive elastic FIFO"]
    RXFIFO --> RXFRM["Frame / CRC / packet format"]
    RXFRM --> SERDES["Serial I/O"]
    SERDES["SERDES"] --> BBP["Baseband processor"]

    HOST["RF baseband processor"] --> TXSER["Serial I/O"]
    TXSER --> TXFRM["Packet validate / depacketize"]
    TXFRM --> TXFIFO["Transmit elastic FIFO"]
    TXFIFO --> DAC["DAC sample plane"]
```

The interface should define at least:

| Item | Purpose |
|---|---|
| Clock domain | Separate source, DAC/ADC, and digital-processing clocks |
| Beat rate | Declared sample/cycle relationship for every bus width |
| Frame format | Lane ordering, I/Q layout, start-of-frame, and idle codes |
| Backpressure | Ready/valid or credit flow control for receive and transmit FIFOs |
| Synchronization | PLL lock, frame alignment, resynchronization, and reset sequence |
| Error handling | FIFO overflow/underflow, CRC, and link-loss reporting |
| Calibration plane | Independent read/write control for gain, timing, and DC correction |

A typical ready/valid receive contract transfers an aligned I/Q word only while
both the producer and consumer assert `valid` and `ready`. An elastic FIFO
absorbs deterministic latency and clock-domain variation, while watchdog logic
reports overflow or underflow instead of silently corrupting an RF burst.

### Integrated ASIC boundaries

The complete ASIC can integrate:

- RF front-end control and low-noise/power-amplifier interfaces,
- PLL and clock distribution,
- time-interleaved receive ADCs,
- DDC, decimation, and calibration logic,
- DUC, interpolation, and filtering logic,
- current-steering transmit DAC,
- reconstruction-filter and driver interfaces,
- lane-based streaming I/O,
- status, diagnostics, and configuration registers.

Integration reduces discrete chip count and package interconnect, but creates
strong layout interactions. Clock, RF, analog supply, digital supply, substrate,
and thermal domains must be isolated and modeled together. Core choices are
therefore a system optimization between sampling rate, resolution, Nyquist
bandwidth, dynamic range, power, area, pin count, and manufacturability.
