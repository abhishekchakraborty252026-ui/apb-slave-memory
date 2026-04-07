# apb-slave-memory

<p align="center">
  <img src="https://img.shields.io/badge/Protocol-AMBA_APB3-blue?style=for-the-badge&logo=arm&logoColor=white" alt="AMBA APB3"/>
  <img src="https://img.shields.io/badge/HDL-SystemVerilog-orange?style=for-the-badge" alt="SystemVerilog"/>
  <img src="https://img.shields.io/badge/Status-Verified-brightgreen?style=for-the-badge" alt="Verified"/>
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License"/>
</p>

<h1 align="center">🔷 AMBA APB Slave Memory 🔷</h1>

<p align="center">
  <strong>A fully verified APB3-compliant slave memory controller implementing the ARM® AMBA® Advanced Peripheral Bus protocol.</strong>
</p>

<p align="center">
  <em>Designed for low-power, low-bandwidth peripheral interfacing in modern SoC architectures.</em>
</p>

---

## 📑 Table of Contents

- [🌐 What is AMBA APB Protocol?](#-what-is-amba-apb-protocol)
- [⚙️ Utility of the Protocol](#️-utility-of-the-protocol)
- [🏭 Where is it Used? — Practical Applications](#-where-is-it-used--practical-applications)
- [📊 AMBA APB vs AHB vs AXI — Comparative Analysis](#-amba-apb-vs-ahb-vs-axi--comparative-analysis)
- [📌 APB3 Protocol Port Description](#-apb3-protocol-port-description)
- [🔗 APB Master & Slave Architecture](#-apb-master--slave-architecture)
- [✍️ Write Data Transfer](#️-write-data-transfer)
- [📖 Read Data Transfer](#-read-data-transfer)
- [🔄 APB FSM — Operating States](#-apb-fsm--operating-states)
- [🏁 Conclusion](#-conclusion)

---

## 🌐 What is AMBA APB Protocol?

**AMBA** (Advanced Microcontroller Bus Architecture) is an open-standard, on-chip interconnect specification published by **ARM Holdings** for designing high-performance embedded microcontrollers and System-on-Chip (SoC) devices.

The **APB (Advanced Peripheral Bus)** is a member of the AMBA protocol family, specifically engineered for **low-bandwidth, low-power peripheral access**. It provides a simple, non-pipelined interface that minimizes power consumption and design complexity — making it the ideal choice for connecting slower peripherals such as UARTs, timers, GPIO controllers, and configuration registers.

> 💡 **Key Insight:** APB acts as the "last mile" of the on-chip bus hierarchy. While high-speed buses (AHB/AXI) handle processor-to-memory traffic, APB efficiently manages communication with peripherals where raw bandwidth is not the priority — **simplicity and power efficiency are.**

### 📜 Protocol Evolution

| Version | Specification | Key Addition |
|---------|--------------|--------------|
| 🟢 APB2 | AMBA 2 | Basic read/write without wait or error |
| 🔵 APB3 | AMBA 3 | Added `PREADY` (wait states) and `PSLVERR` (error response) |
| 🟣 APB4 | AMBA 4 | Added `PPROT` (protection) and `PSTRB` (write strobes) |

> 📘 This repository implements the **APB3** specification, supporting wait states and slave error signaling.

---

## ⚙️ Utility of the Protocol

APB was designed with a clear set of engineering objectives that make it indispensable in modern SoC design:

🔋 **Low Power Consumption** — The non-pipelined, single-clock-edge design minimizes switching activity, reducing dynamic power dissipation. There is no speculative fetching or complex arbitration logic drawing unnecessary current.

🧩 **Minimal Gate Count** — APB requires significantly fewer logic gates than AHB or AXI interfaces. This translates directly to smaller silicon area, lower manufacturing cost, and reduced static leakage power.

🔧 **Design Simplicity** — With only a handful of control signals and a straightforward state machine (IDLE → SETUP → ACCESS), APB slaves can be implemented and verified rapidly, accelerating time-to-market.

🌉 **Bridge-Friendly Architecture** — APB is designed to sit behind an AHB-to-APB or AXI-to-APB bridge. This hierarchical bus topology allows high-speed masters to communicate with slow peripherals without bus contention or performance degradation on the main bus.

🔒 **Deterministic Timing** — Every transfer completes in a known, predictable number of clock cycles (minimum 2 cycles), making APB ideal for real-time systems requiring timing guarantees.

---

## 🏭 Where is it Used? — Practical Applications

APB finds its place across a wide spectrum of embedded and SoC applications:

### 🖥️ SoC & Microcontroller Peripherals
- **UART, SPI, I²C Controllers** — Serial communication modules that operate at kHz–MHz speeds
- **GPIO Controllers** — General-purpose I/O pin configuration and control registers
- **Timer/Counter Modules** — System tick timers, watchdog timers, PWM generators
- **Interrupt Controllers** — Priority encoding and interrupt flag management

### 📱 Mobile & Consumer Electronics
- **Power Management ICs (PMICs)** — Voltage regulator configuration, sleep mode control
- **Display Controllers** — LCD/OLED configuration registers (not framebuffer data)
- **Audio Codec Registers** — Sample rate, gain, and filter configuration

### 🚗 Automotive & Industrial
- **CAN/LIN Bus Controllers** — Automotive network interface configuration
- **ADC/DAC Configuration** — Sampling rate, channel select, and calibration registers
- **Sensor Hub Interfaces** — Accelerometer, gyroscope, and temperature sensor readout

### 🛡️ Security & Networking
- **Crypto Engine Control Registers** — AES/SHA module configuration (not data path)
- **Firewall/Access Control** — Memory protection unit (MPU) register programming
- **Ethernet MAC Configuration** — PHY management, filter setup, and status registers

---

## 📊 AMBA APB vs AHB vs AXI — Comparative Analysis

Understanding where APB fits within the AMBA family is critical for making informed architectural decisions:

| Feature | 🟢 APB | 🔵 AHB | 🔴 AXI |
|---|---|---|---|
| **AMBA Version** | AMBA 2/3/4 | AMBA 2/3 | AMBA 3/4/5 |
| **Pipeline Stages** | Non-pipelined | Single pipeline | Multi-stage pipeline |
| **Data Width** | 8/16/32 bits | 32/64/128 bits | 32/64/128/256/512/1024 bits |
| **Burst Support** | ❌ No | ✅ Yes (4, 8, 16 beat) | ✅ Yes (1–256 beat) |
| **Outstanding Txns** | ❌ No | ❌ No | ✅ Yes (out-of-order) |
| **Separate R/W Channels** | ❌ Shared | ❌ Shared | ✅ Independent (5 channels) |
| **Clock Domains** | Single | Single | Multi-clock supported |
| **Min Transfer Cycles** | 2 cycles | 1 cycle (pipelined) | 1 cycle (pipelined) |
| **Complexity** | ⭐ Low | ⭐⭐ Medium | ⭐⭐⭐ High |
| **Power Consumption** | 🟢 Lowest | 🟡 Moderate | 🔴 Highest |
| **Typical Use Case** | Peripheral registers | On-chip SRAM, DMA | DDR controller, GPU, high-speed DMA |

### 🏗️ Typical SoC Bus Hierarchy

```
┌─────────────────────────────────────────────────────────────────┐
│                        🧠 CPU / Processor                       │
└──────────────────────────┬──────────────────────────────────────┘
                           │
              ┌────────────▼────────────┐
              │   🔴 AXI Interconnect    │  ← High-speed backbone
              │  (High Bandwidth Path)   │
              └────┬──────────────┬─────┘
                   │              │
          ┌────────▼───────┐  ┌──▼──────────────┐
          │  DDR Controller│  │ 🔵 AHB Bus       │ ← Mid-tier bus
          │  (AXI Slave)   │  │ (SRAM, DMA, etc) │
          └────────────────┘  └────────┬─────────┘
                                       │
                              ┌────────▼─────────┐
                              │  AHB-to-APB      │
                              │  🌉 Bridge        │
                              └────────┬─────────┘
                                       │
                    ┌──────────────────▼──────────────────┐
                    │         🟢 APB Bus                   │ ← Peripheral bus
                    ├──────┬──────┬──────┬──────┬────────┤
                    │ UART │ SPI  │ GPIO │Timer │  THIS  │
                    │      │      │      │      │ MEMORY │
                    └──────┴──────┴──────┴──────┴────────┘
```

---

## 📌 APB3 Protocol Port Description

The APB3 interface uses a concise set of signals to manage all read and write transactions:

### 📤 Signals Driven by Master (APB Bridge)

| Signal | Width | Direction | Description |
|--------|-------|-----------|-------------|
| `PCLK` | 1 | Master → Slave | 🕐 **Bus Clock** — All transfers are synchronous to the rising edge of PCLK. |
| `PRESETn` | 1 | Master → Slave | 🔄 **Active-Low Reset** — Asynchronous reset; all slave registers must reset when asserted low. |
| `PADDR` | Up to 32 | Master → Slave | 📍 **Address Bus** — Byte-aligned address of the target register or memory location. |
| `PSEL` | 1 | Master → Slave | ☑️ **Slave Select** — Directly decoded from address; asserted to select this particular slave. |
| `PENABLE` | 1 | Master → Slave | 🔓 **Enable Phase Indicator** — Asserted during the ACCESS phase to distinguish it from SETUP. |
| `PWRITE` | 1 | Master → Slave | ✏️ **Transfer Direction** — HIGH = Write transfer, LOW = Read transfer. |
| `PWDATA` | Up to 32 | Master → Slave | 📝 **Write Data Bus** — Data driven by the master during write transfers. |

### 📥 Signals Driven by Slave

| Signal | Width | Direction | Description |
|--------|-------|-----------|-------------|
| `PRDATA` | Up to 32 | Slave → Master | 📤 **Read Data Bus** — Data driven by the selected slave during read transfers. |
| `PREADY` | 1 | Slave → Master | ⏳ **Ready Signal** — Slave asserts HIGH to indicate transfer completion. Can be held LOW to insert wait states (APB3+). |
| `PSLVERR` | 1 | Slave → Master | ⚠️ **Slave Error** — Asserted HIGH during the final cycle of a transfer to indicate an error condition (APB3+). |

---

## 🔗 APB Master & Slave Architecture

The APB subsystem consists of an **APB Bridge** (master) that translates AHB/AXI transactions into APB transactions, and one or more **APB Slaves** that respond to the decoded address.

```
  ┌──────────────────────────────────────────────────────────────────────────┐
  │                         APB BRIDGE (Master)                             │
  │                                                                         │
  │  ┌──────────────┐    ┌───────────────┐    ┌──────────────────────────┐  │
  │  │ AHB/AXI      │───▶│ Address       │───▶│  Control Signal         │  │
  │  │ Interface     │    │ Decoder       │    │  Generator              │  │
  │  │              │    │ (PSELx gen)   │    │  (PENABLE, PWRITE gen)  │  │
  │  └──────────────┘    └───────────────┘    └──────────────────────────┘  │
  │                                                                         │
  └────┬────────┬──────────┬──────────┬────────────┬──────────┬────────────┘
       │PADDR   │PSEL0     │PSEL1     │PWRITE      │PWDATA    │PENABLE
       │        │          │          │            │          │
  ═════╪════════╪══════════╪══════════╪════════════╪══════════╪════════ APB Bus
       │        │          │          │            │          │
       │   ┌────▼────┐ ┌───▼────┐    │            │          │
       │   │         │ │        │    │            │          │
  ┌────▼───┤ APB     │ │ APB    ├────▼────────────▼──────────▼──────────┐
  │  PADDR │ SLAVE 0 │ │ SLAVE 1│  PWRITE       PWDATA      PENABLE   │
  │        │         │ │        │                                       │
  │        │  THIS   │ │ (UART, │    ┌──────────────────────────┐      │
  │        │ MEMORY  │ │  SPI,  │    │    Slave Internal Logic   │      │
  │        │ SLAVE   │ │  etc.) │    │  ┌──────┐  ┌──────────┐  │      │
  │        │         │ │        │    │  │Memory│  │ Control  │  │      │
  │        │         │ │        │    │  │Array │  │ & Decode │  │      │
  │        │         │ │        │    │  └──────┘  └──────────┘  │      │
  │        │         │ │        │    └──────────────────────────┘      │
  │        │         │ │        │                                       │
  │        ├─────────┤ ├────────┤                                       │
  │        │ PRDATA  │ │ PRDATA │                                       │
  │        │ PREADY  │ │ PREADY │                                       │
  │        │ PSLVERR │ │PSLVERR │                                       │
  └────────┴─────────┘ └────────┘                                       │
                                                                        │
  ══════════════════════════════════════════════════════════════════════ │
```

### 🔑 Port List Summary

| Port Group | Signal | Master | Slave 0 (Memory) | Slave 1 |
|------------|--------|--------|-------------------|---------|
| **Clock & Reset** | `PCLK` | Output | Input | Input |
| | `PRESETn` | Output | Input | Input |
| **Address** | `PADDR[31:0]` | Output | Input | Input |
| **Select** | `PSEL0` | Output | Input | — |
| | `PSEL1` | Output | — | Input |
| **Control** | `PENABLE` | Output | Input | Input |
| | `PWRITE` | Output | Input | Input |
| **Data** | `PWDATA[31:0]` | Output | Input | Input |
| | `PRDATA[31:0]` | Input | Output | Output |
| **Handshake** | `PREADY` | Input | Output | Output |
| **Error** | `PSLVERR` | Input | Output | Output |

---

## ✍️ Write Data Transfer

### 📗 Write Transfer — Without Wait States

A standard write transfer completes in exactly **2 clock cycles**: one SETUP cycle and one ACCESS cycle. The slave asserts `PREADY = 1` immediately during the ACCESS phase, indicating no need for additional time.

```
              ┌───┐   ┌───┐   ┌───┐   ┌───┐   ┌───┐
  PCLK        │   │   │   │   │   │   │   │   │   │
          ────┘   └───┘   └───┘   └───┘   └───┘   └───
              T1      T2      T3      T4      T5
          ─────────┬───────────────────────────────────
  PADDR       X    │    ADDR VALID                     
          ─────────┴───────────────────────────────────
          ─────────┬───────────────────────────────────
  PWDATA      X    │    DATA VALID                     
          ─────────┴───────────────────────────────────
                   ┌───────────────────┐
  PSEL            │                   │                
          ────────┘                   └────────────────
                           ┌─────────┐
  PENABLE                 │         │                  
          ────────────────┘         └──────────────────
                   ┌───────────────────┐
  PWRITE          │                   │                
          ────────┘                   └────────────────
                           ┌─────────┐
  PREADY    ───────────────│  HIGH   │─────────────────
          (default HIGH)   └─────────┘
               │           │         │
               ▼           ▼         ▼
             IDLE       SETUP     ACCESS
                                (transfer
                                completes)
```

**🔍 Cycle-by-Cycle Walkthrough:**

1. **T1 → T2 (SETUP Phase):** The master drives `PADDR`, `PWDATA`, and `PWRITE` (HIGH). `PSEL` is asserted. `PENABLE` remains LOW — signaling this is the setup cycle.
2. **T2 → T3 (ACCESS Phase):** `PENABLE` goes HIGH. The slave recognizes the valid write request. Since `PREADY` is HIGH (no wait needed), the slave latches `PWDATA` into the addressed memory location at the rising edge of T3. Transfer completes.

---

### 📙 Write Transfer — With Wait States

When a slave requires additional processing time (e.g., slow memory write, ongoing internal operation), it holds `PREADY = 0` during the ACCESS phase to insert **wait states**. The ACCESS phase extends until the slave asserts `PREADY = 1`.

```
              ┌───┐   ┌───┐   ┌───┐   ┌───┐   ┌───┐   ┌───┐
  PCLK        │   │   │   │   │   │   │   │   │   │   │   │
          ────┘   └───┘   └───┘   └───┘   └───┘   └───┘   └──
              T1      T2      T3      T4      T5      T6
          ─────────┬───────────────────────────────────────────
  PADDR       X    │            ADDR VALID                     
          ─────────┴───────────────────────────────────────────
          ─────────┬───────────────────────────────────────────
  PWDATA      X    │            DATA VALID                     
          ─────────┴───────────────────────────────────────────
                   ┌───────────────────────────────────┐
  PSEL            │                                   │        
          ────────┘                                   └────────
                           ┌───────────────────────────┐
  PENABLE                 │                           │        
          ────────────────┘                           └────────
                   ┌───────────────────────────────────┐
  PWRITE          │                                   │        
          ────────┘                                   └────────
                                               ┌─────┐
  PREADY                                      │     │        
          ─────────────────────────────────────┘     └────────
               │           │         │     │         │
               ▼           ▼         ▼     ▼         ▼
             IDLE       SETUP    ACCESS  ACCESS    ACCESS
                                 (wait)  (wait)  (complete)
```

**🔍 Cycle-by-Cycle Walkthrough:**

1. **T1 → T2 (SETUP):** Identical to the no-wait case. Master drives address, data, and control signals.
2. **T2 → T3 (ACCESS — Wait):** `PENABLE` asserted. Slave holds `PREADY = 0` → the bus stalls. Address and data remain stable.
3. **T3 → T4 (ACCESS — Wait):** Slave still processing. `PREADY` remains LOW. The bus continues to wait.
4. **T4 → T5 (ACCESS — Complete):** Slave asserts `PREADY = 1`. Data is written at the rising edge of T5. Transfer completes.

> ⚠️ **Important:** The number of wait states is determined entirely by the slave. The master has no mechanism to abort a stalled transfer — it must wait indefinitely until `PREADY` is asserted.

---

## 📖 Read Data Transfer

### 📗 Read Transfer — Without Wait States

A read transfer also completes in **2 clock cycles**. The slave places valid data on `PRDATA` during the ACCESS phase while holding `PREADY = 1`.

```
              ┌───┐   ┌───┐   ┌───┐   ┌───┐   ┌───┐
  PCLK        │   │   │   │   │   │   │   │   │   │
          ────┘   └───┘   └───┘   └───┘   └───┘   └───
              T1      T2      T3      T4      T5
          ─────────┬───────────────────────────────────
  PADDR       X    │    ADDR VALID                     
          ─────────┴───────────────────────────────────
                   ┌───────────────────┐
  PSEL            │                   │                
          ────────┘                   └────────────────
                           ┌─────────┐
  PENABLE                 │         │                  
          ────────────────┘         └──────────────────
  PWRITE  ─────────────────────────────────────────────
          (LOW — Read)
          ─────────────────────────┬─────────┬─────────
  PRDATA         X                │DATA VALID│    X    
          ─────────────────────────┴─────────┴─────────
                           ┌─────────┐
  PREADY    ───────────────│  HIGH   │─────────────────
               │           │         │
               ▼           ▼         ▼
             IDLE       SETUP     ACCESS
                                (data sampled
                                 at T3 edge)
```

**🔍 Cycle-by-Cycle Walkthrough:**

1. **T1 → T2 (SETUP):** The master drives `PADDR` and sets `PWRITE = 0` (read). `PSEL` asserted, `PENABLE` LOW.
2. **T2 → T3 (ACCESS):** `PENABLE` asserted. The slave decodes the address and drives the corresponding data onto `PRDATA`. With `PREADY = 1`, the master samples `PRDATA` at the rising edge of T3.

---

### 📙 Read Transfer — With Wait States

For reads requiring additional latency (e.g., slow ROM, peripheral status polling), the slave inserts wait states by holding `PREADY = 0`.

```
              ┌───┐   ┌───┐   ┌───┐   ┌───┐   ┌───┐   ┌───┐
  PCLK        │   │   │   │   │   │   │   │   │   │   │   │
          ────┘   └───┘   └───┘   └───┘   └───┘   └───┘   └──
              T1      T2      T3      T4      T5      T6
          ─────────┬───────────────────────────────────────────
  PADDR       X    │            ADDR VALID                     
          ─────────┴───────────────────────────────────────────
                   ┌───────────────────────────────────┐
  PSEL            │                                   │        
          ────────┘                                   └────────
                           ┌───────────────────────────┐
  PENABLE                 │                           │        
          ────────────────┘                           └────────
  PWRITE  ─────────────────────────────────────────────────────
          (LOW — Read)
          ─────────────────────────────────────┬───────┬───────
  PRDATA              X                       │ VALID │  X    
          ─────────────────────────────────────┴───────┴───────
                                               ┌─────┐
  PREADY                                      │     │        
          ─────────────────────────────────────┘     └────────
               │           │         │     │         │
               ▼           ▼         ▼     ▼         ▼
             IDLE       SETUP    ACCESS  ACCESS    ACCESS
                                 (wait)  (wait)  (complete)
```

**🔍 Cycle-by-Cycle Walkthrough:**

1. **T1 → T2 (SETUP):** Standard setup — address driven, `PWRITE = 0`.
2. **T2 → T4 (ACCESS — Wait):** Slave needs extra time. `PREADY = 0`. The slave prepares the data internally.
3. **T4 → T5 (ACCESS — Complete):** Slave drives valid `PRDATA` and asserts `PREADY = 1`. The master samples the data at the rising edge of T5.

> 📝 **Note:** The slave must only drive valid `PRDATA` in the **same cycle** it asserts `PREADY = 1`. Driving data before that cycle is permitted but not required.

---

## 🔄 APB FSM — Operating States

The APB protocol is governed by a simple **3-state finite state machine** that controls all transfers. This simplicity is one of APB's greatest strengths — reducing design risk and verification complexity.

### 🗺️ State Diagram

```
                          ┌─────────────────────────────┐
                          │                             │
                          │  No transfer requested      │
                          │  (PSEL = 0, PENABLE = 0)    │
                          ▼                             │
                   ╔═════════════╗                      │
          ┌───────▶║             ║──────────────────────┘
          │        ║  🟢 IDLE    ║
          │        ║             ║
          │        ╚══════╤══════╝
          │               │
          │               │ Transfer requested
          │               │ (PSEL = 1, PENABLE = 0)
          │               ▼
          │        ╔═════════════╗
          │        ║             ║
          │        ║  🟡 SETUP   ║ ─── Always 1 cycle
          │        ║             ║
          │        ╚══════╤══════╝
          │               │
          │               │ Always transitions
          │               │ (PSEL = 1, PENABLE = 1)
          │               ▼
          │        ╔═════════════╗
          │        ║             ║◀──────────┐
          │        ║  🔵 ACCESS  ║           │ PREADY = 0
          │        ║             ║───────────┘ (wait state)
          │        ╚══════╤══════╝
          │               │
          │               │ PREADY = 1
          │               │ (transfer complete)
          │               │
          │        ┌──────┴──────┐
          │        │             │
          │  No    │  Another    │ Yes
          │  more  │  transfer   │
          │  xfer  │  pending?   │
          │        │             │
          │        └──┬──────┬───┘
          │           │      │
          └───────────┘      │
             back to         │
              IDLE           │
                             ▼
                      Back to SETUP
                    (next transfer begins
                     immediately — pipelining
                     of SETUP phase)
```

### 📋 State Descriptions

#### 🟢 IDLE State
- **Entry Condition:** Reset or no transfer pending
- **Signal State:** `PSEL = 0`, `PENABLE = 0`
- **Behavior:** The bus is idle. No slave is selected. The master monitors for new AHB/AXI requests to translate into APB transfers.
- **Exit:** Transitions to **SETUP** when a new transfer is initiated.

#### 🟡 SETUP State
- **Entry Condition:** Transfer initiated by the bridge
- **Signal State:** `PSEL = 1`, `PENABLE = 0`
- **Behavior:** The master drives `PADDR`, `PWRITE`, and `PWDATA` (for writes). The selected slave recognizes its `PSEL` assertion and prepares for the transfer. This state lasts exactly **one clock cycle**.
- **Exit:** Always transitions to **ACCESS** on the next rising clock edge.

#### 🔵 ACCESS State
- **Entry Condition:** Transition from SETUP
- **Signal State:** `PSEL = 1`, `PENABLE = 1`
- **Behavior:** The actual data transfer occurs. The slave signals completion via `PREADY`:
  - `PREADY = 1` → Transfer completes. Data is written/read at the next clock edge.
  - `PREADY = 0` → Wait state inserted. The bus remains in ACCESS until `PREADY` is asserted.
- **Exit Conditions:**
  - `PREADY = 1` and **no pending transfer** → returns to **IDLE**
  - `PREADY = 1` and **pending transfer** → transitions directly to **SETUP** (back-to-back transfers)

### 🧮 FSM Implementation (Verilog Snippet)

```verilog
// APB FSM State Encoding
typedef enum logic [1:0] {
    ST_IDLE   = 2'b00,   // 🟢 No active transfer
    ST_SETUP  = 2'b01,   // 🟡 Address & control phase
    ST_ACCESS = 2'b10    // 🔵 Data transfer phase
} apb_state_t;

apb_state_t current_state, next_state;

// State Transition Logic
always_comb begin
    case (current_state)
        ST_IDLE: begin
            if (transfer_request)
                next_state = ST_SETUP;
            else
                next_state = ST_IDLE;
        end

        ST_SETUP: begin
            next_state = ST_ACCESS;  // Always 1 cycle
        end

        ST_ACCESS: begin
            if (PREADY) begin
                if (another_transfer_pending)
                    next_state = ST_SETUP;  // Back-to-back
                else
                    next_state = ST_IDLE;
            end else begin
                next_state = ST_ACCESS;  // Wait state
            end
        end

        default: next_state = ST_IDLE;
    endcase
end
```

---

## 🏁 Conclusion

The **AMBA APB Slave Memory** implementation in this repository demonstrates a complete, protocol-compliant peripheral memory module designed for integration into modern SoC bus hierarchies. By adhering to the APB3 specification, this design delivers:

✅ **Protocol Compliance** — Full APB3 support including `PREADY`-based wait state insertion and `PSLVERR` error signaling, ensuring interoperability with any AMBA-compliant bridge or interconnect.

✅ **Minimal Resource Footprint** — The 3-state FSM and streamlined data path keep gate count low, making this IP ideal for area-constrained designs and low-power applications.

✅ **Verification-Friendly Design** — The deterministic, non-pipelined nature of APB simplifies functional verification. Every transfer is observable, predictable, and traceable.

✅ **Educational Value** — This project serves as a practical reference for engineers and students learning AMBA bus protocols, SoC design methodology, and hardware description language best practices.

> 🎯 **The APB protocol reminds us that not every problem requires the most complex solution.** In a world of ever-increasing bus bandwidth demands, APB elegantly solves the peripheral access problem with simplicity, predictability, and efficiency — proving that the right tool for the job is often the simplest one that works.

---

<p align="center">

**📚 References & Further Reading**

</p>

- [ARM AMBA APB Protocol Specification (IHI 0024E)](https://developer.arm.com/documentation/ihi0024/latest/)
- [ARM AMBA AHB Protocol Specification](https://developer.arm.com/documentation/ihi0033/latest/)
- [ARM AMBA AXI Protocol Specification](https://developer.arm.com/documentation/ihi0022/latest/)

---

<p align="center">
  <em>Designed with 💙 for the VLSI & SoC design community</em>
</p>
<p align="center">
  ⭐ Star this repository if you found it useful!
</p>
