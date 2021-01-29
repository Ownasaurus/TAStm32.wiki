# Interfacing the gaming console with the TAStm32
Support for multiple consoles is accomplished in a modular fashion using RJ45 ports and cables designed by micro500. According to https://github.com/micro500/TASLink, "Cables were built with Eurocable brand CAT5 which is foil+braided shielded with a thick jacket." The design is as follows:

RJ45 should be wired as T568B

![Consoles through RJ45](https://github.com/Ownasaurus/TAStm32/blob/master/Images/hardware_pinmaps/hardware_rj45_v2.png?raw=true)
![Pin numbering](https://github.com/Ownasaurus/TAStm32/blob/master/Images/hardware_pinmaps/Rj45plug-8p8c.png?raw=true)

![NES](https://github.com/Ownasaurus/TAStm32/blob/master/Images/hardware_pinmaps/hardware_nes_v2.png?raw=true)
![SNES](https://github.com/Ownasaurus/TAStm32/blob/master/Images/hardware_pinmaps/hardware_snes_v2.png?raw=true)

![N64](https://github.com/Ownasaurus/TAStm32/blob/master/Images/hardware_pinmaps/hardware_n64_v2.png?raw=true)
![GCN](https://github.com/Ownasaurus/TAStm32/blob/master/Images/hardware_pinmaps/hardware_gc_v2.png?raw=true)

![Genesis](https://github.com/Ownasaurus/TAStm32/blob/master/Images/hardware_pinmaps/hardware_genesis_v2.png?raw=true)

Unlike the N64, the NES and SNES support multiple data lines. The NES supports up to 3 data lines, which are officially named D0, D3, and D4. (Don't ask me what happened to D1 and D2!) The SNES supports up to 2 data lines plus one I/O select pin, which are officially named D0, D1, and I/O. However to simplify this in the code, The three data lanes are referred to as D0, D1, and D2. For NES, D0 = D0, D1 = D3, and D2 = D4. For SNES, D0 = D0, D1 = D1, and D2 = I/O. The cables are designed accordingly. The N64, GCN, and Genesis cables have been designed to work through the RJ45 interfaces as well.

# Pin Map for NUCLEO-F446RE Dev Board
![Pin Map](https://github.com/Ownasaurus/TAStm32/blob/master/Images/pinmap.png)


# Latest PCB, v3
![PCB v3](https://github.com/Ownasaurus/TAStm32/blob/master/Images/pcb_v3.png)

# Latest Case, v3
![Case v3](https://github.com/Ownasaurus/TAStm32/blob/master/Images/case_v3.png)
![Case v3 alternate angle](https://github.com/Ownasaurus/TAStm32/blob/master/Images/case_v3%202.png)