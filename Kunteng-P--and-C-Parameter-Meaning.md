MS_D->Gauge_Factor=lcd_configuration_variables.ui8_motor_characteristic; (Parameter P1) Overall assist gain, range 0 ... 255

MS_D->Regen_Factor=lcd_configuration_variables.ui8_C1; (Parameter C1) strenght of regen with brake lever, range 1 ... 8

lcd_configuration_variables.ui8_P2; (Parameter P2) Number of serial cell-blocks in battery, range 0 ... 7, 0 = 10s (36V battery), 1 = 13s (48V Battery)

MS_D->Gauge_Ext_Torq_Flag=lcd_configuration_variables.ui8_P3; (Parameter P3) Torquesensor Mode: 0 = Bottom Bracket Sensor (IGH Motor), 1 = Internal Strain Gauge

MS_D->Throttle_Function=lcd_configuration_variables.ui8_P4; (Parameter P4) Throttle function: 0 = Throttle override for power and regen, 1 = throttle always for linear regen  

lcd_configuration_variables.ui8_C2; (Parameter C2) Maximum Battery Current in mA 0 = 10000, 1 = 12000, .... ui16_Battery_Current_Max[8]={10000,12000,14000,16000,18000,20000,25000,30000};  

MS_D->Filter=lcd_configuration_variables.ui8_C4+4; (Parameter C4) Filter setting. Torque is filtered over 2^(C4+4) samples.  

Send_CAN_Command(REG_MOTOR_TORQUE_GAUGE_GAIN, (uint16_t)lcd_configuration_variables.ui8_C5*255/10);(Parameter C5) Gauge Gain setting in ten steps gain = C5*25.5  

[Kunteng UART protocol description](https://endless-sphere.com/forums/viewtopic.php?f=2&t=73471&p=1324745&hilit=kunteng+protocol+hacked#p1109048)