# Bill Of Materials
## Required Tools
You will need the following tools to assemble this printer.

Qty | Description
--: | ---------------------------------------------------------
  1 | Multimeter for checking wiring.
  1 | Soldering iron.
  1 | Small rubber mallet to help convince some parts to join.
  1 | Mineral oil for lubrication.
  1 | Fine grit sandpaper to clean up the rails.
  1 | Optional cyanoacrylate glue. (super-glue)

## Electronics
You'll need controller electronics to drive the Snappy.  Here's what I recommend.  Prices given are based on what I found on Amazon with a cursory search. All parts found had free shipping options. All costs are in US Dollars.

Qty | Description                                     | Total Cost
--: | ----------------------------------------------- | ---------:
  1 | Power Supply, 120W. (300W w/ Heated Bed)        |       ~$20
  1 | Controller electronics. (RAMPS1.4+2560+Pololus) |       ~$45
  3 | Mechanical microswitch end-stops and wiring.    |       ~$ 5
  5 | NEMA17 Stepper Motors, 40mm length, 1m cable    |       ~$65
  1 | J-Head Extruder hot end w/heater, thermistor.   |       ~$32
  2 | 40mm 12v 2-pin cooling fan.                     |       ~$ 4
 1m | Wire, dual conductor, 22 gauge, stranded        |       ~$ 1 
  1 | Heated Build Platform. (optional)               |       ~$ 9

## Hardware
You'll need the following Hardware to build the cartesian frame:

Qty   | Description                                    | Total Cost
----: | ---------------------------------------------- | ---------:
2.4Kg | Plastic Filament.  (@ $35/Kg)                  |       ~$85
    1 | Extruder Drive Gear                            |       ~$ 4
    1 | 686 bearing.                                   |       ~$ 1
    1 | Borosilicate glass build platform. (213x200mm) |       ~$22
    4 | Mini binder clips.                             |       ~$ 3

## Total Cost
Not counting shipping costs, time, and labor.
- ~$287 without Heated Bed.
- ~$305 with Heated Bed.

## Printed Parts
All parts should be printable inside a 150mm x 150mm x 110mm build volume.
The sled end-cap part, which is longer than 150mm, can be printed diagonally. 

Recommended slicer settings:
- 3 perimeters layers
- 3 top and bottom layers
- 0.3 or smaller layer height
- 20% or better infill
- grid/rectangular infill
- No support necessary
- No Raft or brim necessary

You will need to print out the following parts:

Qty | Name                      | Image                                | Typical Print Time
--: | ------------------------- | ------------------------------------ | ------------------:
  1 | Slop Calibrator ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/slop_calibrator_parts.stl)) | ![](slop_calibrator_parts.png) | 1:10
  2 | Rail Motor Segment ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/rail_motor_segment_parts.stl)) | ![](rail_motor_segment_parts.png) | 4:01
  1 | Drive Gears ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/drive_gear_parts.stl)) | ![](drive_gear_parts.png) | 0:47
  4 | Motor Mount Plates ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/motor_mount_plate_parts.stl)) | ![](motor_mount_plate_parts.png) | 3:45
 10 | Rail Segment ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/rail_segment_parts.stl)) | ![](rail_segment_parts.png) | 5:04
  8 | Slider Sled ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/sled_parts.stl)) | ![](sled_parts.png) | 3:32
  2 | X-Y Joiner ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/xy_joiner_parts.stl)) | ![](xy_joiner_parts.png) | 2:12
  4 | Sled Endcap ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/sled_endcap_parts.stl)) | ![](sled_endcap_parts.png) | 1:33
  1 | Platform Supports ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/platform_support_parts.stl)) | ![](platform_support_parts.png) | 1:56
  3 | Rail Endcap ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/rail_endcap_parts.stl)) | ![](rail_endcap_parts.png) | 2:12
  2 | Y-Z Bottom Joiner ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/yz_joiner_parts.stl)) | ![](yz_joiner_parts.png) | 5:20
  4 | Support Legs ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/support_leg_parts.stl)) | ![](support_leg_parts.png) | 1:35
  2 | Z Joiner ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/z_joiner_parts.stl))                            | ![](z_joiner_parts.png) | 3:40
  1 | J-Head Extruder Platform ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/jhead_platform_parts.stl)) | ![](jhead_platform_parts.png) | 4:49
  1 | Extruder Motor Clip ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/extruder_motor_clip_parts.stl)) | ![](extruder_motor_clip_parts.png) | 1:22
  1 | Extruder Idler & Latch ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/extruder_idler_parts.stl)) | ![](extruder_idler_parts.png) | 0:32
  1 | Extruder Fan Shroud ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/extruder_fan_shroud_parts.stl)) | ![](extruder_fan_shroud_parts.png) | 0:52
  1 | Extruder Fan Clip ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/extruder_fan_clip_parts.stl)) | ![](extruder_fan_clip_parts.png) | 0:27
  1 | Cooling Fan Shroud ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/cooling_fan_shroud_parts.stl)) | ![](cooling_fan_shroud_parts.png) | 0:44
  1 | Spool Holder ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/spool_holder_parts.stl)) | ![](spool_holder_parts.png) | 3:39
  2 | Cable Chain Links ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/cable_chain_link_parts.stl)) | ![](cable_chain_link_parts.png) | 3:56
  1 | Cable-Chain Mounts ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/cable_chain_mount_parts.stl)) | ![](cable_chain_mount_parts.png) | 1:29

And one of the following motherboard mounts, depending on which electronics you use:

Qty | Name         | Image                                | Typical Print Time
--: | ------------ | ------------------------------------ | ------------------:
  1 | RAMPS MotherBoard Mount ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/ramps_mount_parts.stl)) | ![](ramps_mount_parts.png) | 3:47
  1 | RAMBo MotherBoard Mount ([download](https://github.com/revarbat/snappy-reprap/blob/master/STLs/rambo_mount_parts.stl)) | ![](rambo_mount_parts.png) | 3:39

So, overall, about 160+ hours of printing.