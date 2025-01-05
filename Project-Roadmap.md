This page is an overview of the Project's Roadmap.
Broken up into three (3) phases.

# Phase 1:

## Outcomes:

Amiga A500 configuration:

CPU: 68000

Chipset: OCS-A500

Chip RAM: 512 kB

Fast RAM: 0 Kb

Slow RAM: 512 Kb





With this configuration it should be possible to configure all Amiga models / configurations that have the OCS (Original Chipset) as they all use 1 MB or less of RAM.  Except the A2500 which uses a different CPU and Amiga CDTV which uses a CD-ROM drive.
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

## Outcomes:
Delivery of the Enhanced Chipset (ECS).
This chip set became available in the Amiga 500+, Amiga 600, and the Amiga 3000 series.
However, will not be able to support the A3000 configuration as the MiSTer Amiga core does not include support for the 68030 CPU.

A500+ and the A600 models shipped with 1 Mb of RAM, therefore supported based on the Core release in Phase 1.




# Phase 3

## Outcomes:
Delivery of the Advanced Graphics Architecture (AGA) chipset.

Support Amigas:
* Amiga 1200
* CD32

Cannot currently support the A4000 models as these were shipped with CPU modes, 68EC030, 68040, and 68060.
If FPGA models of these become available, then it may be possible to incorporate them.


**Stage 1:**
* Use of the 68020 CPU.  Note: The original Amigas shipped with an "economy" / reduced version of the 68020.  The MiSTer Amiga Core does not include this CPU.
* Enhancement to how thee Mega 65 memory is used.  A1200 and CD32 shipped with 2 Mb of RAM, may need to change the use of RAM on the Mega65 FPGA to accommodate this.  To be determined.

**Stage 2:**
* Virtual CD-ROM drive.   Required for the CD32.  But maybe also useful for other Amiga models.



