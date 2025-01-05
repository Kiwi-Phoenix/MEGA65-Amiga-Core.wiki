This page is an overview of the Project's Roadmap.
Broken up into three (3) phases.

# Phase 1:

## Outcomes:

Amiga A500 configuration:
CPU: 68000
Chipset: OCS -A500
Chip RAM: 512 Kb
Fast RAM: 0 Kb
Slow RAM: 512 Kb

With this configuration it should be possible to all Amiga models / configurations that have the OCS (Original Chipset) as they all use 1 MB or less of RAM.  Except the A2500 which uses a different CPU and Amiga CDTV which uses a CD-ROM drive.
I.e. Amiga 1000, A2000, A500

**Development Approach:**
* Port the MiSTer Amiga Core to the Mega 65 platform using the MiSTer2Mega65 framework.
* Preserve the original MiSTer Amiga Core so that the Mega 65 Amiga Core can benefit from any updates to the MiSTer Amiga Core.

**Stage 1:**
* Delivery of base configuration.
* Update M2M to include "time buffered core" wrapper.
  This is to deal with the HyperRAM Latency.
* Use HyperRAM instead of SDRAM so that the Mega 65 Amiga Core will work for R3 owners.
* Minimum of 1 virtual FDD. (MVP - Minimal Viable Product).  Note:  MiSTer Amiga Core supports 4 virtual FDDs and it should be possible to release with support for all 4.

**Stage 2:**
* Support for HDD.  Required for A2000s that ship with an HDD.  Also required for future phases where HDD became standard with all Amiga releases.
* Support for Mega 65 3.5" internal drive.   Allows users to use "real" Amiga disks.


# Phase 2




