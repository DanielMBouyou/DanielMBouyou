<a href="https://portfolio-daniel-b3eb03.pages.inpt.fr/"><img src="assets/banner.svg" width="100%" alt="Daniel M'Bouyou. I design and verify digital circuits. Looking for an FPGA internship in 2028."></a>

Electronics engineering student at ENSEEIHT in Toulouse, France. EU citizen.<br>
I write VHDL and C, and I check circuits with simulation, SAT proofs and gate-level replays.

**[Portfolio](https://portfolio-daniel-b3eb03.pages.inpt.fr/)** · **[CV](https://portfolio-daniel-b3eb03.pages.inpt.fr/assets/pdf/CV_FPGA_EN.pdf)** · **[LinkedIn](https://www.linkedin.com/in/daniel-m-bouyou-360869257)** · **[Email](mailto:danielmbouyou@gmail.com)**

## Projects

<p>
<a href="https://portfolio-daniel-b3eb03.pages.inpt.fr/opensource.html#yosys"><img src="assets/yosys.webp" width="49%" alt="Yosys. A pass changed the circuit. I proved it and fixed it. 2 pull requests merged."></a>
<a href="https://portfolio-daniel-b3eb03.pages.inpt.fr/project-protocol-emulator.html"><img src="assets/protocol-chip.webp" width="49%" alt="A protocol chip for Tiny Tapeout. USB verified down to the gate-level netlist. 166,243 cycles compared."></a>
<a href="https://portfolio-daniel-b3eb03.pages.inpt.fr/project-aetherarray.html"><img src="assets/aetherarray.webp" width="49%" alt="AetherArray. Phased-array controller in VHDL, Artix-7, 100 MHz. 260 / 260 simulation checks."></a>
<a href="https://portfolio-daniel-b3eb03.pages.inpt.fr/project-drone-localisation.html"><img src="assets/drone.webp" width="49%" alt="Drone detection, 54th Signal Regiment. Three radio stations that only listen. 15 m median error, one flight."></a>
<a href="https://portfolio-daniel-b3eb03.pages.inpt.fr/activity-anvil-loopy.html"><img src="assets/anvil-h1.webp" width="49%" alt="ANVIL H1. Flight software and power board of an electric hopper. 9 flight campaigns by the team."></a>
<a href="https://portfolio-daniel-b3eb03.pages.inpt.fr/activity-n7-racing.html"><img src="assets/can-lab.webp" width="49%" alt="CAN Lab, N7 Racing. STM32 firmware tested against simulated car traffic. 600 frames/s, five minutes, no loss."></a>
</p>

## Experience

<table>
<tr><td width="200"><a href="https://portfolio-daniel-b3eb03.pages.inpt.fr/experience-sogeclair.html"><img src="assets/logo-sogeclair.webp" width="180" alt="SOGECLAIR Simulation"></a></td><td><b>Embedded firmware</b> · SOGECLAIR Simulation<br><sub>Client mission at N7 Consulting</sub><br>I take part in the migration of a flight-simulator I/O board from an XC167 to an STM32H753: firmware architecture, integration code and test tools. Not validated on the target board yet.</td></tr>
<tr><td width="200"><a href="https://portfolio-daniel-b3eb03.pages.inpt.fr/experience-n7-consulting.html"><img src="assets/logo-n7-consulting.webp" width="180" alt="N7 Consulting"></a></td><td><b>Chief Technology Officer</b> · N7 Consulting<br><sub>Since February 2026</sub><br>Technical direction across 30+ projects: scoping, architecture, coordination of consultants. I also write code on missions, such as flight software on a Zynq SoC.</td></tr>
<tr><td width="200"><a href="https://portfolio-daniel-b3eb03.pages.inpt.fr/experience-laplace-anyfields.html"><img src="assets/logo-laplace-anyfields.webp" width="180" alt="LAPLACE laboratory and Anyfields"></a></td><td><b>Research intern, antennas</b> · LAPLACE laboratory and Anyfields<br><sub>June to July 2026</sub><br>Antenna arrays, PCB structures and VNA measurements. Four-patch array with 11.68 dBi of simulated realised gain.</td></tr>
<tr><td width="200"><a href="https://portfolio-daniel-b3eb03.pages.inpt.fr/experience-asr.html"><img src="assets/logo-asr-nettoyage.webp" width="180" alt="ASR Nettoyage"></a></td><td><b>Software engineering intern</b> · ASR Nettoyage<br><sub>July to October 2026</sub><br>I built the company's ERP, in production since August 2026, and the pipeline that builds and deploys it.</td></tr>
</table>

## Merged fixes

| Project | What was wrong | Pull request |
|---|---|---|
| **Yosys** | An optimisation dropped a truncation, so the circuit no longer matched the source code | [#6130](https://github.com/YosysHQ/yosys/pull/6130), [#6131](https://github.com/YosysHQ/yosys/pull/6131) |
| **libiio** | A negative error code was read as a huge length to discard | [#1524](https://github.com/analogdevicesinc/libiio/pull/1524) |
| **scikit-rf** | Time gate off centre, automatic gate in the wrong unit, wrong wave definition | [#1416](https://github.com/scikit-rf/scikit-rf/pull/1416), [#1425](https://github.com/scikit-rf/scikit-rf/pull/1425), [#1426](https://github.com/scikit-rf/scikit-rf/pull/1426) |
| **Meep** | The solver silently ignored part of a material's conductivity | [#3275](https://github.com/NanoComp/meep/pull/3275) |

17 pull requests merged in 9 repositories, counted on 29 December 2026. The others are tests, documentation and tooling in CMSIS-DSP, ESP-IDF, Zephyr, TheRock, picotool and libiio. [Full list](https://portfolio-daniel-b3eb03.pages.inpt.fr/opensource.html).
