# Commands
## Computer to TAStm32
    'A' - 'D': Feeds the configured run with new data. See below for details
    'R': Reset/clear all configuration
    'S': setup:
        'A' - 'D': Run to configure:
            'M': N64 run:
                0x00: (1 byte int) number of controllers
            'S': SNES run:
                ??? TBD
            'N': NES run:
                ??? TBD
## TAStm32 to Computer
    0x01R - Reset successful
    0x01S - Setup successful
    'A' - 'D': The configured run latched with new data,
               so the buffer wants another frame of input
    0xFF - Prefix (A,B,C,D,R,S) not understood
    0xFE - run number (A,B,C,D) not recognized
    0xFD - Number of controllers (should be 1,2,3,4) not recognized
    0xFC - Console type (should be 'M','S','N') not understood
    0xB0 - Buffer is full so more run data could not be added (B0 = Buffer Overrun)
    0xB2 - Buffer is empty so more run data could not be provided to the console (B2 = Buffer Underrun)

# Examples
Reset all runs

    Send 0x52 ('R')

Reset all runs and program single controller run for N64

    Send 0x52 ('R') 0x53 ('S') 0x41 ('A') 0x4D ('M') 0x01

Reset all runs and program dual controller run for N64

    Send 0x52 ('R') 0x53 ('S') 0x41 ('A') 0x4D ('M') 0x02

Send data for Run 1/A with 1 controller

    Send 0x41 ('A') 0xFF 0xFF 0xFF 0xFF

# N64 Input Data

    0x0001 C-Right
    0x0002 C-Left
    0x0004 C-Down
    0x0008 C-Up
    0x0010 R
    0x0020 L
    0x0040 (reserved/unused)
    0x0080 (reserved/unused)
    0x0100 Digital Pad Right
    0x0200 Digital Pad Left
    0x0400 Digital Pad Down
    0x0800 Digital Pad Up
    0x1000 Start
    0x2000 Z
    0x4000 B
    0x8000 A

Plus 1 byte for the X axis and 1 byte for the Y axis

# SNES Input Data


    0x0001   4 Button
    0x0002   3 Button
    0x0004   2 Button
    0x0008   1 Button
    0x0010   R Button
    0x0020   L Button
    0x0040   X Button
    0x0080   A Button

    0x0100   Dpad Right
    0x0200   Dpad Left
    0x0400   Dpad Down
    0x0800   Dpad Up
    0x1000   Start Button
    0x2000   Select Button
    0x4000   Y Button
    0x8000   B Button
