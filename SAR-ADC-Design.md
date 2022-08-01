# SAR ADC Design
The following document details all notes on the design of the SAR ADC.

# Pin List
- VDD
  - 1.8V
- VSS
  - Ground
- Clk
  - ?? MHz clock range....
- V_in_p
  - Positive differential input to the ADC
- V_in_n
  - Negative differential input to the ADC
- Done
  - _
- D_out1
  - Serial output bit 1 at Clk frequency
- D_out2
  - Serial output bit 2 at Clk frequency


| io pin | user project | sar adc | notes |
| :--- | :--- | :--- | :--- |
| VCCD1 | VCCD1 | VDD | 1.8V |
| VSSD1 | VSSD1 | VSS | GND | 
| mprj_io[13] | io_in[13] | Clk | |
| mprj_io[12] | gpio_analog[6] | V_in_p | |
| mprj_io[11] | gpio_analog[7] | V_in_n | |
| mprj_io[10] | io_out[10] | Done | oeb[10] => VSSD1|
| mprj_io[9] | io_out[9] | D_out0 | oeb[9] => VSSD1 |
| mprj_io[8] | io_out[8] | D_out1 | oeb[8] => VSSD1 |