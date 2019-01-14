# Commands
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

# Examples
Reset all runs and program single controller run for N64

    Send 0x52 0x53 0x41 0x4D 0x01

Reset all runs and program dual controller run for N64

    Send 0x52 0x53 0x41 0x4D 0x02

Send data for Run 1/A with 1 controller

    Send 0x41 0xFF 0xFF 0xFF 0xFF