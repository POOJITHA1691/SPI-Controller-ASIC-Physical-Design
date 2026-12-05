# SPI-Controller-ASIC-Physical-Design
ASIC physical implementation of an SPI controller using Qflow and Yosys, covering the RTL-to-GDSII design flow.

## Project Overview

This project demonstrates the ASIC physical implementation of a Serial Peripheral Interface (SPI) controller using open-source Electronic Design Automation (EDA) tools. The implementation covers the RTL-to-GDSII design flow, including logic synthesis, floorplanning, placement, static timing analysis, routing, physical verification and layout generation.

The objective is to transform a Verilog-based SPI controller into a technology-specific physical layout and understand the various stages involved in ASIC implementation.

## SPI Protocol

Serial Peripheral Interface (SPI) is a synchronous, full-duplex serial communication protocol commonly used for communication between processors and peripheral devices.

SPI uses four primary signals:

| Signal | Description |
|--------|-------------|
| MOSI | Master Out Slave In |
| MISO | Master In Slave Out |
| SCLK | Serial Clock |
| SS | Slave Select |

## Design Features

- 32-bit Wishbone bus interface
- Configurable transfer length up to 128 bits
- 16-bit programmable clock divider
- 32 slave-select outputs
- Full-duplex serial communication
- MSB-first and LSB-first transmission
- Configurable transmit and receive clock edges
- Interrupt generation
- Separate 8-bit SPI slave module

## RTL Architecture

The SPI master controller consists of a top-level control module, a programmable clock generator and a serial data transmission and reception module. A separate SPI slave module supports master-slave communication.

```mermaid
flowchart TD
    A[Wishbone Bus Interface] <--> B[SPI Top Module]
    B --> C[Clock Generator]
    B <--> D[Shift Register]
    C --> D
    C -->|SCLK| E[SPI Slave]
    D -->|MOSI| E
    E -->|MISO| D
    B -->|Slave Select| E
```

## Source Files

| File | Description |
|------|-------------|
| `spi_top.v` | Top-level SPI master controller and Wishbone interface |
| `spi_clgen.v` | Programmable serial clock generation |
| `spi_shift.v` | Serial data transmission and reception |
| `spi_defines.v` | Configuration macros and register definitions |
| `spi_slave.v` | Separate 8-bit SPI slave module |
| `timescale.v` | Simulation time unit and precision |
| `spi_top.ys` | Yosys synthesis script |

The physical implementation uses `spi_top` as the top-level module. The separate SPI slave module is not part of the synthesized master controller.

## Tools and Technologies

| Tool | Application |
|------|-------------|
| Verilog HDL | Register Transfer Level design |
| Qflow | ASIC physical design flow |
| Yosys | Logic synthesis |
| ABC | Logic optimization and technology mapping |
| GrayWolf | Standard-cell placement |
| Vesta | Static timing analysis |
| Qrouter | Physical routing |
| Magic | Layout visualization and DRC |
| Netgen | Layout versus schematic verification |
| Ubuntu | Linux development environment |
| VirtualBox | Virtual development environment |

**Technology Library:** OSU018 (180 nm), as specified in the synthesis script.

## Physical Design Flow

```mermaid
flowchart TD
    A[Verilog RTL] --> B[Logic Synthesis]
    B --> C[Technology Mapping]
    C --> D[Floorplanning]
    D --> E[Standard Cell Placement]
    E --> F[Pre-Route STA]
    F --> G[Routing]
    G --> H[Post-Route STA]
    H --> I[Layout Migration]
    I --> J[Design Rule Checking]
    J --> K[Layout Versus Schematic]
    K --> L[GDSII Layout]
```

## Physical Design Implementation

### 1. Qflow Environment Setup

The physical design environment is configured using Qflow on Ubuntu through VirtualBox. Qflow integrates multiple open-source EDA tools to perform the ASIC implementation flow.

The graphical interface is invoked using:

```bash
qflow gui
```

### 2. Logic Synthesis

Logic synthesis is performed using Yosys to convert the Verilog RTL into a technology-mapped gate-level netlist.

The synthesis process includes:

- RTL translation
- Hierarchy elaboration
- Logic optimization
- Flip-flop mapping
- Technology mapping
- Netlist generation

ABC is used for combinational logic optimization and technology mapping.

**Tool:** Yosys

**Output:** Technology-mapped gate-level netlist

### 3. Floorplanning

Floorplanning establishes the physical structure of the design by defining the core area, aspect ratio, standard-cell placement rows and available routing resources.

An effective floorplan helps improve area utilization, routability and timing performance.

### 4. Standard-Cell Placement

GrayWolf assigns physical locations to the synthesized standard cells within the available core area.

The primary objectives of placement are:

- Minimizing interconnection wirelength
- Avoiding cell overlaps
- Reducing routing congestion
- Improving timing performance
- Efficient utilization of the core area

**Tool:** GrayWolf

**Output:** Placed standard-cell design

### 5. Pre-Route Static Timing Analysis

Static Timing Analysis is performed before detailed routing to evaluate the timing characteristics of the placed design.

The analysis involves:

- Setup time
- Hold time
- Propagation delay
- Clock-to-Q delay
- Critical paths
- Timing slack

**Tool:** Vesta

### 6. Routing

Qrouter establishes physical electrical connections between the placed standard cells using metal layers and vias.

Routing connects the signals according to the synthesized netlist while considering technology-specific routing constraints.

**Tool:** Qrouter

**Output:** Routed physical design

### 7. Post-Route Static Timing Analysis

Timing analysis is performed after routing to evaluate the effect of physical interconnections on circuit performance.

Post-route analysis considers routed interconnect information to provide a more realistic assessment of signal propagation delays.

**Tool:** Vesta

### 8. Layout Migration

The routed design is converted into a physical layout representation compatible with Magic.

This enables layout visualization, extraction and physical verification.

### 9. Design Rule Checking (DRC)

Design Rule Checking verifies whether the physical layout satisfies the geometric constraints of the selected semiconductor technology.

The checks include:

- Minimum metal width
- Minimum spacing
- Via placement
- Contact enclosure
- Technology-specific geometric restrictions

**Tool:** Magic

### 10. Layout Versus Schematic (LVS)

Layout Versus Schematic verification compares the extracted physical layout netlist with the reference netlist.

The verification checks device consistency and electrical connectivity to identify possible mismatches.

**Tool:** Netgen

### 11. GDSII Generation

GDSII represents the final physical layout of the integrated circuit, including standard-cell geometries, metal interconnections, vias and technology layers.

**Tool:** Magic

**Output:** GDSII layout

## Implementation Results

The physical design implementation is documented through tool-generated outputs and layout visualizations.

The results include:

- Qflow environment configuration
- Logic synthesis
- Standard-cell placement
- Static timing analysis
- Physical routing
- Layout visualization
- Design rule checking
- Layout versus schematic verification
- Final physical layout

Implementation screenshots are organized in the `results` directory.

## Repository Structure

```text
SPI-Controller-ASIC-Physical-Design/
│
├── rtl/
│   ├── spi_top.v
│   ├── spi_clgen.v
│   ├── spi_shift.v
│   ├── spi_defines.v
│   └── timescale.v
│
├── simulation/
│   └── spi_slave.v
│
├── scripts/
│   └── spi_top.ys
│
├── results/
│   └── Physical design screenshots
│
└── README.md
```

## Key Learning Outcomes

- Understanding the SPI communication protocol and RTL architecture.
- Understanding the complete RTL-to-GDSII design methodology.
- Working with technology-specific standard-cell libraries.
- Performing logic synthesis and technology mapping.
- Understanding floorplanning and standard-cell placement.
- Analyzing timing paths, setup time, hold time and slack.
- Understanding physical routing and interconnect delays.
- Exploring physical verification through DRC and LVS.
- Gaining practical experience with open-source ASIC design tools.

## Future Enhancements

- Functional verification using SystemVerilog and UVM.
- Detailed power, performance and area analysis.
- Timing optimization and congestion reduction.
- Implementation using advanced semiconductor technology libraries.
- Comparison of physical design results across different technology nodes.

## Conclusion

This project demonstrates the physical implementation of a Verilog-based SPI controller using an open-source ASIC design flow. The implementation provides practical understanding of the transformation from RTL to physical layout through synthesis, placement, routing, timing analysis and physical verification.

## Acknowledgment

The SPI master RTL is based on the open-source OpenCores SPI controller. Original copyright and licensing notices are retained in the respective source files.

The primary contribution of this project is the ASIC physical implementation and documentation of the RTL-to-GDSII design flow.
