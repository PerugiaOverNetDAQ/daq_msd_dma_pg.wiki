The HPS shall collect scientific data from the FPGA and send them to the central DAQ system. It embeds the Amstrong Linux distribution, from which we run a custom application.

# C++ HPS Software
The system shall be compiled with the `arm-linux-gnueabihf` that comes with the Intel software. For compatibility with other systems, we use the Linaro distribution, and in particular [Linaro 6.2.1-2016](https://releases.linaro.org/components/toolchain/binaries/6.2-2016.11/arm-linux-gnueabihf/). A copy of the compiler can be found in out internal [FOOT INFN sharepoint](https://istnazfisnucl.sharepoint.com/sites/FOOTMSD/Documenti%20condivisi/General/DAQ).

## Interface with the FPGA
The interface with the FPGA consists in a circular buffer implemented in the RAM memory of the HPS: the FPGA directly writes events into the RAM, while the HPS reads them. Additional details can be found in the master thesis of A. Savarese.

The files and classes that include such interface are:
 - _circular.h_: circular_buffer class
 - _EventCircularBuffer.h_: Public _circular_buffer_
 - _FpgaIOBase.cpp/h_: low-level routines for FPGA
 - _FpgaInterface.cpp/h_: Public _FpgaIOBase_, high-level routines for FPGA
 - _hps\_0.h_: header file exported from the Platform Designer tool, that incldes addresses of all the peripherals for the HPS

Generic classes for FOOT detectors:
 - _DAQServerInterface.cpp/hh_: generic DAQ interface
 - _SOCServerInterface.cpp/hh_: public _DAQServerInterface_, FPGA interface that uses _FpgaInterface.cpp/h_
 - _SOCSimuServerInterface.cpp/hh_: public _DAQServerInterface_, emulates FPGA data

## Interface with the central DAQ system
This interface consists in a TCP server to receive commands, transmit scientific data, and transmit telemetries.

The files and classes that include such interface are:
 - _TDAQServerBase.cpp/hh_: Instantiates a _DAQServerInterface_ to interact with the central DAQ and the FPGA.
 - _TDAQServerStandAlone.cpp/hh_: dunno :) Stand-Alone meaning that it does not listen to the central DAQ?

## TCP Sockets
TCP client and server sockets are coded in _tcpacceptor_, _tcpconnector_, and _tcpstream_.

## Utilities
 - _printInfo.cpp_: Print the info of the gateware (including its version)
 - _testRegs.cpp_


---
# Linux Image and Services
The DE10-Nano comes with a Angstrom linux distribution. A working image can be found at the [FOOT INFN sharepoint](https://istnazfisnucl.sharepoint.com/sites/FOOTMSD/Documenti%20condivisi/General/DAQ).

## Flashing FPGA
In the original image, in order to configure the FPGA with the gateware after boot, the `de10-nano-fpga-init.service` executes the script `/usr/bin/de10-nano-fpga-init.sh`. The service can be found in `/lib/systemd/system`.

We customized the FPGA flashing by commenting out the execution of the `de10-nano-fpga-init.sh` script and by adding a dedicated service (in the `/etc/systemd/system/` folder). The name of the service is `firmwareload.service`, and depending on the image, it can launch either the `mount.sh` or the `flashGW.sh` script.

## Running DAQ
To run the DAQ, a user shall login via SSH to the desired DE10-Nano, go to the `~/BO/sw/` and run the script `dq.sh`. The script executes the `MainTDAQServer`, which logs and prints the status in the standard output.

The `daq.service` tries to automate this process, and writes the log in the `~/BO/sw/status.log` file. To check the status, the user shall read this file (`tail -f`, e.g.). At the time of writing (24-Jul-2022), this service is still to be added.

### IP Address
Each board needs a static ip address, usually in the subnet `192.168.1.x`. This can be achieved via `~/lanconfig.sh`, by updating the script with the wanted address. In alternative, the user can use connmanctl: `connmanctl config ethernet_000000000000_cable --ipv4 manual <ip address> <netmask> <gateway>`.

It can also be useful to update the hostname with a meaningful one:
```
vi /etc/hostname -> update the hostname
vi /etc/hosts    -> edit all the old hostnames
reboot
```

### Controlling Multiple Terminals
In case multiple DE10-Nano are needed, a usefule tool to control them at the same time is clusterssh, or [cssh](https://github.com/duncs/clusterssh). In Ubuntu, it can be installed via the packet manager: `apt install clusterssh nux-tools`.

