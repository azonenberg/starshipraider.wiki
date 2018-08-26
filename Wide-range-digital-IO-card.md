## I2C address map

* 8'h28: ADC for tracking VCCO_REF
* 8'h44: IO expander for driving LEDs and selecting IO banks
* 8'h80: INA226 on VCCO rail
* 8'ha0: [[24C04 IO card descriptor EEPROM|IO-card-eeprom]]
* 8'ha4: reserved for [[24C04 probe card descriptor EEPROM|Probe-card-eeprom]]
* 8'hc0: DAC for input threshold
* 8'hc2: DAC for VCCO