Adrian/witchy from Binary Dinosaurs says:


You use the PUN: or RDR: device depending how your system is set up. To get a binary down to my Sorcerer I UNLOAD it in a CP/M emulator to get a HEX file then transmit that down using RealTerm. On the Sorcerer end you need LOAD.COM on your CP/M disk (or second disk in B:) then do this:

PIP filename=RDR:

(send file down from RealTerm, HEX files normally have CTRL-Z at the end which is EOF, if your file doesn’t you can send the CTRL-Z from the input window)

LOAD filename

Just the PIP command is needed if you’re sending text down. You can also send files back using the LST: device and ‘capture’ in RealTerm.

PIP LST:=filename

If all of this doesn’t work check how the device redirection is configured with STAT DEV: - if everything is pointing at TTY: then PIP won’t work. I need to change this on my CP/M 2.2 disk but with 1.4 it works.

-- 
adrian/witchy