# Interfacing the gaming console with the TAStm32
Support for multiple consoles is accomplished in a modular fashion using RJ45 ports and cables designed by micro500. According to https://github.com/micro500/TASLink, "Cables were built with Eurocable brand CAT5 which is foil+braided shielded with a thick jacket." The design is as follows:

![NES/SNES/N64 through RJ45](https://github.com/Ownasaurus/TAStm32/blob/master/Images/hardware.png)

![Pin numbering](http://www.zytrax.com/images/rj45_top_front.gif)

Unlike the N64, the NES and SNES support multiple data lines. The NES supports up to 3 data lines, which are officially named D0, D3, and D4. (Don't ask me what happened to D1 and D2!) The SNES supports up to 2 data lines plus one I/O select pin, which are officially named D0, D1, and I/O. However to simplify this in the code, The three data lanes are referred to as D0, D1, and D2. For NES, D0 = D0, D1 = D3, and D2 = D4. For SNES, D0 = D0, D1 = D1, and D2 = I/O. The cables are designed accordingly.

# Pin Map for NUCLEO-F446RE Dev Board
![Pin Map](https://github.com/Ownasaurus/TAStm32/blob/master/Images/pinmap.png)


# Custom PCB v2
![TAStm32 PCB v2](https://644db4de3505c40a0444-327723bce298e3ff5813fb42baeefbaa.ssl.cf1.rackcdn.com/325b6d1542c48caca8f2a9fc063e28f3.png)
![TAStm32 PCB v2](https://644db4de3505c40a0444-327723bce298e3ff5813fb42baeefbaa.ssl.cf1.rackcdn.com/82b28dd346de88efa5c17845e7fe1e8b.png)

# 3D Case
![3D Case](https://github.com/Ownasaurus/TAStm32/blob/master/Images/Render1.png)
![3D Case](https://github.com/Ownasaurus/TAStm32/blob/master/Images/Render2.png)
![3D Case](https://github.com/Ownasaurus/TAStm32/blob/master/Images/Render3.png)
