# Yosys:HDL轉邏輯電路

* https://yosyshq.net/
    * Github: https://github.com/YosysHQ/yosys
    * ScreenShot: https://yosyshq.net/yosys/screenshots.html
    * Documentation: https://yosyshq.net/yosys/documentation.html

## Script: Documentation

* Yosys Script 當中有很多指令，以下是一個範例：

File: show_cmos.ys

```
# read design
read_verilog counter.v
hierarchy -check

# high-level synthesis
proc; opt; fsm; opt; memory; opt

# low-level synthesis
techmap; opt

# map to target architecture
dfflibmap -liberty cmos_cells.lib
abc -liberty cmos_cells.lib

# split larger signals
splitnets -ports; opt
```

指令還有很多，這些指令的意義，請參考 Yosys Documentation

* https://yosyshq.net/yosys/documentation.html



