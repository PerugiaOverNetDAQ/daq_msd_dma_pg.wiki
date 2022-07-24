# DAQ (DMA version) for the MSD FOOT experiment
Welcome to the daq_msd_dma_pg wiki! This repository contains the FPGA and HPS systems for the [Terasic DE10-Nano board](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=1046) with the Intel Cyclone V FPGA.

This is an adaptation of the system developed by the INFN Bologna group, including (but not only) M. Villa, A. Savarese, E. Vezzali, S. Biondi, and R. Ridolfi.

There are three main folders:
- c_code: Software that runs in the HPS-side of the Cyclone V. Written in c++.
- ip: FPGA gateware, Intel/Altera Intellectual Properties
- logic: FPGA gateware, custom system. Written (mostly) in VHDL.