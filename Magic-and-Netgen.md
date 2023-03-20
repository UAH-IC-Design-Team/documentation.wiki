# Magic

# Starting Magic
Tim Edwards recommends starting magic with the following options.  
```
magic -d XR -rcfile $PDK_ROOT/sky130A/libs.tech/magic/sky130A.magicrc
```
These options set magic to use Cairo for graphics and gives magic a startup script rather than a techfile. The script does a lot more than the techfile. It loads device generators and a lot of other things. 

Alternatively you can copy the `sky130A.magicrc` to the working directory and name it `.magicrc` you don't need to run the `-rcfile` option. 

# Basic ideas of Magic
- Creates mask layers by "painting" and "erasing". 
- Other tools use objects, but magic uses painting. 
- It is interpreter based. 
- Magic generates implant layers by algorithm. 
- Draw contacts by area, fill 
  - You don't have to draw contacts. It generates them.
- Use many composite types. 
  - So you don't have to draw implant layers. 

# DRC
## DRC Styles
```
drc style drc(full)
drc style drc(fast)
drc style drc(routing)
```
Fast is the default! So for small analog designs you must switch to Full!

## DRC Batch File
```
#!/bin/sh
magic -dnull -noconsole << EOF > $2
load $1
select top cell
puts [drc listall why]
quit 
EOF
```

## Abstract Views?
- There's something tricky about this with DRC...

## DRC in open-sourced tools is tricky
- Use both Magic and KLayout to check DRC!!

# Odd Things
- Since magic generates some layers, the magic view and the GDS will not be the same. 
- Further, GDS generation is rather slow...
- To see mask layers run `cif see xxx` where `xxx` is the mask. Such as `THKOX, PPLUS, etc`. 
- Density Rules: `cif cover MET3`
  - Automated density checking script in precheck. 
  - There is an automated generator script...
  - You can also use a fill block layer to prevent fill. 
- Antenna Rules, there's a lot here....

# Laying out Digital Designs by hand in Magic
- **Untapped Standard Cells:** Standard cells do **NOT** connect power rails to nwell or substrate
- **Tap Cells:** specific cells exist in each standard cell library to make well and substrate connections
- **low-density taps:** 15um between taps allowed from 50um inside padframe; otherwise rule is 6um.
- This will only be flagged with `Full` DRC
  - DRC will flag as "Latchup Issue"

# Extract to Spice
In magic the layout can be extracted to a spice netlist by first **saving** the layout and then running the following commands:
```
extract all
ext2spice lvs
ext2spice -o <name of outputfile>.spice
```
Slightly different magic netlist extraction
```
ext2spice hierarchy on
ext2spice scale off
ext2spice cthresh infinite 
extract all
ext2spice -o <name of outputfile>.spice
save
```

# Layout Vs. Schematic (LVS) in Netgen
In netgen the following command may be used to compare the spice netlist from Xschem and the spice netlist from Magic:
```
lvs netlist1.spice netlist2.spice
```
However, often times an error saying the netlist from Magic has no devices occurs. This is due to no instantiation of the top module being written to the spice netlist. Editing the netlist is one solution, however a cleaner solution is to run:
```
lvs netlist1.spice "netlist2.spice top_module"
```
This will instantiate `top_module` and compare. 

# Leonardo's Paracitic Extraction
```
select top cell
extract do resistance
extract do capacitance
extract do coupling
extract all
ext2sim labels on
ext2sim
# ext2spice -d *copiar o texto das instâncias dos transistores - contém Ad/s, Pd/s
extresist simplify on
extresist tolerance 10
extresist
ext2spice cthresh 0
ext2spice rthresh infinite
ext2spice extresist on
ext2spice -y 5 -o <name>_PEX.spice
```

# Antenna
```
ANTENNA:
--Magic--
crashbackups stop
drc off
snap internal
select top cell
expand
extract do local
extract no all
extract all
antennacheck
```