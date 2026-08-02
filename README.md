<div align="center">

# Hi 👋, I'm Shreenidhi V

### RTL Design & Verification | Digital IC Design | FPGA → ASIC

<a href="https://www.linkedin.com/in/shreenidhiv/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:shreenidhiv17@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://github.com/shreenxdhi"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>

</div>

<br>

<div align="center">
<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&pause=1000&color=58A6FF&center=true&vCenter=true&width=600&lines=RTL+Design+%7C+Functional+Verification;Verilog+%2F+SystemVerilog;FPGA+to+ASIC+%E2%80%94+RTL-to-GDSII;Building+silicon-ready+digital+logic" alt="Typing SVG" />
</div>

<br>

## About Me

I'm an Electronics and Communication Engineering student focused on **RTL design and functional verification** — writing synthesizable Verilog/SystemVerilog and carrying it through real FPGA and ASIC front-end flows, not just simulation. My projects go from testbench to tapeout: RTL → synthesis → physical design → GDSII, using open-source Sky130 tooling.

Currently serving as **Vice President of ECSA** (Electronics & Communication Students Association), where I run FPGA and RTL design workshops for 100+ members and lead the "Zap It Up" competition series.

- 🔭 Currently building hardware accelerators and digital IC design flows (Verilog/SystemVerilog → Sky130 GDSII)
- 🌱 Deepening expertise in RTL-to-GDSII physical design (synthesis, floorplanning, place-and-route, STA)
- 🎯 Targeting frontend VLSI roles — **RTL Design** and **Design Verification**
- 💬 Ask me about UART/SPI/I2C/AXI4 protocol design, FSM architecture, or open-source ASIC flows (Yosys/OpenROAD/LibreLane)
- 📍 Based in Bengaluru, India

<br>

## 🛠️ Tech Stack

**HDLs & Verification**
<p>
<img src="https://img.shields.io/badge/Verilog-1a1a1a?style=flat-square" />
<img src="https://img.shields.io/badge/SystemVerilog-2b2b2b?style=flat-square" />
<img src="https://img.shields.io/badge/GTKWave-0f766e?style=flat-square" />
<img src="https://img.shields.io/badge/Icarus_Verilog-334155?style=flat-square" />
</p>

**EDA Tools & Flows**
<p>
<img src="https://img.shields.io/badge/Cadence_Genus-cc0000?style=flat-square" />
<img src="https://img.shields.io/badge/Cadence_Virtuoso-cc0000?style=flat-square" />
<img src="https://img.shields.io/badge/Vivado-ba1200?style=flat-square" />
<img src="https://img.shields.io/badge/Yosys-4b5563?style=flat-square" />
<img src="https://img.shields.io/badge/OpenROAD-1e3a8a?style=flat-square" />
<img src="https://img.shields.io/badge/LibreLane-0f172a?style=flat-square" />
<img src="https://img.shields.io/badge/Sky130_PDK-f59e0b?style=flat-square" />
</p>

**Protocols & Concepts**
<p>
<img src="https://img.shields.io/badge/UART-informational?style=flat-square" />
<img src="https://img.shields.io/badge/SPI-informational?style=flat-square" />
<img src="https://img.shields.io/badge/I2C-informational?style=flat-square" />
<img src="https://img.shields.io/badge/AXI4-informational?style=flat-square" />
<img src="https://img.shields.io/badge/FSM_Design-6d28d9?style=flat-square" />
<img src="https://img.shields.io/badge/Computer_Architecture-6d28d9?style=flat-square" />
</p>

**Programming & Platforms**
<p>
<img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" />
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/MATLAB-orange?style=flat-square" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
</p>

<br>

## 🚀 Featured Work

<table>
<tr>
<td width="50%" valign="top">

### [QVision — Hardware-Accelerated QR Engine](https://github.com/shreenxdhi/QVision)
**Verilog · FPGA (Spartan-3) · Reed-Solomon ECC · LibreLane · Sky130 · VGA**

RTL modules — UART receiver, Reed-Solomon ECC decoder, dual-port framebuffer controller with 640×480 @ 60 Hz VGA output — for a real-time, FPGA-deployed QR decoding pipeline. Carried through a complete **RTL-to-GDSII flow** on LibreLane/Sky130 to a taped-out layout.

</td>
<td width="50%" valign="top">

### [Streaming Image Processing Accelerator](https://github.com/shreenxdhi/Image-Processing-Hardware)
**Verilog · SystemVerilog · Yosys · OpenROAD · Sky130**

Pipelined Sobel edge-detection accelerator verified against a Python/OpenCV golden model with **zero pixel mismatches** across 222,720 pixels. Synthesized to Sky130 HD (79,968 cells) and closed timing in OpenROAD at 33 MHz with 0.87 ns setup slack.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [UART Controller](https://github.com/shreenxdhi/UART-Controller)
**Verilog · SystemVerilog · Icarus Verilog · Vivado**

Synthesizable, parameterized full-duplex UART controller with configurable baud-rate generation. Verified with SystemVerilog testbenches and taken through the Vivado implementation flow to a Basys3 FPGA bitstream.

</td>
<td width="50%" valign="top">

### DMA Controller
**SystemVerilog · AXI4**

Dual-channel AXI4 DMA controller with a self-checking SystemVerilog testbench, built around a full study of the AXI4 protocol's five channels.

</td>
</tr>
</table>

<br>

## 🏆 Leadership & Achievements

- **Vice President, ECSA** — organized FPGA/RTL/embedded systems workshops for 100+ members; launched the "Zap It Up" competition series (+40% participation); coordinated 3+ inter-college technical events for 200+ participants each.
- **Pratibha Puraskar — State Rank 19**: Karnataka Government merit award for top-performing PUC students statewide.
- Maintain public RTL/FPGA repositories with detailed documentation, testbenches, and simulation waveforms for reproducibility.

<br>

## 🎓 Education

**B.E., Electronics and Communication Engineering** — Bangalore Institute of Technology (2023 – 2027), CGPA 8.5/10.0

<br>

## 📊 GitHub Stats

<div align="center">
<img height="165" src="https://github-readme-stats.vercel.app/api?username=shreenxdhi&show_icons=true&theme=dark&hide_border=true&bg_color=0d1117&title_color=58A6FF&icon_color=58A6FF" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=shreenxdhi&layout=compact&theme=dark&hide_border=true&bg_color=0d1117&title_color=58A6FF" />
</div>

<div align="center">
<img src="https://streak-stats.demolab.com?user=shreenxdhi&theme=dark&hide_border=true&background=0d1117&ring=58A6FF&fire=58A6FF" />
</div>

<div align="center">
<img src="https://github-readme-activity-graph.vercel.app/graph?username=shreenxdhi&theme=react-dark&hide_border=true&bg_color=0d1117&color=58A6FF&line=58A6FF&point=ffffff" />
</div>

<br>

<div align="center">

![Profile Views](https://komarev.com/ghpvc/?username=shreenxdhi&color=58A6FF&style=flat-square&label=Profile+Views)

*Last updated: August 2026*

</div>
