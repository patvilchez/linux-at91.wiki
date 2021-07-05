# Welcome to Linux4SAM
Welcome to the main starting point for Linux OS on Microchip Microprocessors. Its aim is to centralize information about Linux kernel and open source projects on those products based on Arm cores (aka !AT91).  

Our goal is to be an interface with open source projects that include AT91 support. We do not want to duplicate information but to link as much as possible to good resources available on the Web. 

Keep an eye on this website as it has been designed for instant update. We will try to make it live with the open source community and update !AT91 information in those pages. To keep yourself informed, add WebRss or WebAtom feeds in your usual news reader.

Questions, feedback, patches and enhancement are the way open source communities live. Go to LinksToCommunities page for a natural way to interact with material presented on this website. 

# Latest News
New demo available for *SAMA5D2 XPLAINED, !SAMA5D27 SOM1 EK, !SAMA5D27 WLSOM1 EK, !SAMA5D2 ICP* and *SAM9X60 EK* boards. Based on updated components:%BR%
   * Linux kernel *5.4.x* (+ LTS maintenance updates up to *v5.4.81*)
   * !AT91Bootstrap 3.10.2 with support for all [[https://www.microchip.com/en-us/products/microcontrollers-and-microprocessors/32-bit-mpus/sip-and-som/system-in-package][SAM9X60-SiP]] variants
   * U-Boot 2020.01 with [[Linux4SAM.PDADetectionAtBoot][PDA screen detection at boot time]], [[Linux4SAM.UsingFITwithOverlays][FIT image support]] and [[Linux4SAM.PatchingDTinUboot][overlay support]]
   * New version for *[[https://www.microchip.com/egt][Microchip Ensemble Graphics Toolkit]]* (!EGT) *1.1* and associated applications
      * Better performance due to more accurate damage regions
      * Consolidation of sizer layout and rework of the grid layout
      * Progress bars, now supports stop / resume
   * New version for WILC driver and firmware and jump to version *15.4.1*
      * Better handling of SPI interface at low speed, better performance in SPI
      * Fix suspend / resume function number in SDIO mode
      * Better management of power sequence and DT power / reset specification