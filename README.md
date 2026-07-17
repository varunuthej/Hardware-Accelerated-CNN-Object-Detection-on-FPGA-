# Hardware Accelerated CNN Object Detection on FPGA

A custom RTL-based CNN accelerator for real-time object detection on the Xilinx Kria KV260 FPGA. This project implements a complete hardware-software co-design flow using Verilog, Vivado, AXI interfaces, and PYNQ to accelerate CNN inference for edge AI applications.

---

## Overview

This project presents a fully custom CNN accelerator developed entirely in Verilog HDL without relying on vendor AI accelerators or pre-built IPs. The accelerator executes a lightweight 7-layer TinyDetector CNN using INT8 quantization and interfaces with the ARM Cortex-A53 Processing System via AXI-Lite and AXI-Stream DMA.

The design emphasizes low latency, high throughput, and efficient hardware utilization through parallel processing elements, BRAM-based buffering, and DSP-accelerated convolution.

---

## Features

- Custom 7-layer TinyDetector CNN hardware accelerator
- RTL implementation using Verilog HDL
- 16 parallel convolution processing elements
- INT8 quantized inference
- BRAM-based streaming architecture
- DSP48E2-based Multiply-Accumulate (MAC) operations
- AXI-Lite control interface
- AXI-Stream DMA data transfer
- PYNQ-based software integration
- Real-time object detection on Xilinx Kria KV260

---

## System Architecture

```text
Input Image
      |
      v
ARM Cortex-A53 (Python)
      |
   AXI DMA
      |
------------------------------
        FPGA Fabric
------------------------------
Line Buffer
      |
Window Generator
      |
Convolution Engine
      |
Channel Processor
      |
ReLU + Quantization
      |
CNN Compute Unit
      |
AXI Stream Output
------------------------------
      |
ARM Processor
      |
Bounding Box Decoder
      |
Non-Maximum Suppression
      |
Detected Objects
```

---

## Project Structure

```text
Hardware-Accelerated-CNN/
|
|-- rtl/
|   |-- line_buffer.v
|   |-- window_gen_3x3.v
|   |-- window_gen_4x4.v
|   |-- conv_engine.v
|   |-- conv_channel_proc.v
|   |-- cnn_compute_unit.v
|   |-- cnn_pipeline_top.v
|
|-- software/
|   |-- inference.py
|   |-- preprocess.py
|   |-- postprocess.py
|
|-- models/
|-- docs/
|-- images/
|-- README.md
```

---

## Hardware Modules

### Line Buffer (`line_buffer.v`)

- Stores previous image rows using BRAM.
- Implements circular buffering for streaming image processing.
- Uses optimized read-before-write memory access.

### Window Generator (`window_gen_3x3.v`, `window_gen_4x4.v`)

- Generates sliding convolution windows.
- Supports both 3×3 and 4×4 convolution kernels.
- Uses shift registers for continuous pixel streaming.
- Compensates for BRAM latency using pipeline synchronization.

### Convolution Engine (`conv_engine.v`)

- Performs INT8 convolution operations.
- Implements parallel Multiply-Accumulate (MAC) computation.
- Uses a balanced adder-tree architecture.
- Maps multipliers to DSP48E2 slices for high performance.

### Channel Processor (`conv_channel_proc.v`)

- Performs multi-channel accumulation.
- Adds layer bias values.
- Applies quantization.
- Implements hardware ReLU activation.
- Includes output saturation logic.

### CNN Compute Unit (`cnn_compute_unit.v`)

- FSM-based controller for the complete CNN pipeline.
- Coordinates image streaming and layer execution.
- Controls all hardware modules.
- Supports 16 parallel convolution lanes.

### Top-Level Pipeline (`cnn_pipeline_top.v`)

- Integrates all hardware modules.
- Provides AXI-Lite configuration interface.
- Implements AXI-Stream data interface.
- Supports DMA-based communication.
- Ready for integration in Vivado Block Design.

---

## CNN Architecture

| Layer | Operation |
|-------|-----------|
| Conv1 | 4×4 Convolution |
| Conv2 | 3×3 Convolution |
| Conv3 | 4×4 Convolution |
| Conv4 | 3×3 Convolution |
| Conv5 | 3×3 Convolution |
| Conv6 | 3×3 Convolution |
| Detection Head | 1×1 Convolution |

---

## Software Workflow

1. Load the FPGA bitstream using PYNQ.
2. Configure weights and biases through AXI-Lite.
3. Allocate DMA buffers.
4. Resize and preprocess the input image.
5. Stream image data to the FPGA using AXI DMA.
6. Execute CNN inference on hardware.
7. Retrieve output feature maps.
8. Decode bounding box predictions.
9. Apply Non-Maximum Suppression (NMS).
10. Display final object detections.

---

## Performance

| Platform | Inference Time |
|----------|---------------:|
| Kria KV260 FPGA | 76.5 ms |
| Intel Core i7 | ~489 ms |
| ARM Cortex-A53 | ~2200 ms |

The FPGA implementation achieves significantly lower inference latency through hardware parallelism, DSP acceleration, and efficient memory architecture.

---

## Tools and Technologies

- Verilog HDL
- Xilinx Vivado
- Xilinx Kria KV260
- AXI-Lite
- AXI-Stream
- AXI DMA
- BRAM
- DSP48E2
- Python
- PYNQ
- PyTorch
- INT8 Quantization

---

## Future Improvements

- Support multi-class object detection.
- Expand the accelerator to a 14-layer CNN.
- Increase DSP utilization for higher throughput.
- Implement hardware-based Non-Maximum Suppression.
- Optimize pipeline scheduling and memory bandwidth.
- Support larger image resolutions.

---

## Authors

-Mula Varun Uthej Reddy
