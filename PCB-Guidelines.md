# Devices board Guidelines
If device don't require UART RX and TX pins microhal reduced connector should be used. Board dimensions should be equal to 700x800 mil in case of reduced connector and 900x800 mil when standard connector will be used.

# PCB librarys links
- microhal connector library with reduced pin count for [Circut Maker](https://circuitmaker.com/Components/Details/CMP-2q23h2cwhjlfm8s6r7i8-1) and [Eagle](https://github.com/microHAL/microhal/tree/devel/hardware/eagle%20libs)
- microhal connector library for [Circuit Maker](https://circuitmaker.com/Components/Details/CMP-6a3uyflm72uf0am1b36s-2) and [Eagle](https://github.com/microHAL/microhal/tree/devel/hardware/eagle%20libs)

# PCB Checklist
- [ ] Board have microhal.org text.
- [ ] Board have github.com/microhal text.
- [ ] Board have board or device name, best on both sides.
- [ ] All external connector are described. 
- [ ] Board have version number. 
- [ ] If board contain sensor that is measuring few axis data, that axis should be marked on silkscrean layer.
- [ ] All schematic sheet have to have meaningful name specified.
