MS_D->Gauge_Factor=lcd_configuration_variables.ui8_motor_characteristic; (Parameter P1) Overall assist gain, range 0 ... 255

MS_D->Regen_Factor=lcd_configuration_variables.ui8_C1; (Parameter C1) strenght of regen with brake lever, range 1 ... 8

lcd_configuration_variables.ui8_P2; (Parameter P2) Number of serial cell-blocks in battery, range 0 ... 7, 0 = 10s (36V battery), 1 = 13s (48V Battery)

MS_D->Gauge_Ext_Torq_Flag=lcd_configuration_variables.ui8_P3; (Parameter P3) Torquesensor Mode: 0 = Bottom Bracket Sensor (IGH Motor), 1 = Internal Strain Gauge

[Kunteng UART protocol description](https://endless-sphere.com/forums/viewtopic.php?f=2&t=73471&p=1324745&hilit=kunteng+protocol+hacked#p1109048)