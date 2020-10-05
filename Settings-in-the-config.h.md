CALIB_GAUGE: Value is used to calculate the motor power setpoint from the assistlevel-setting in the Kunteng-display and the internal strain gauge value  

CALIB_EXT_TORQUE: calibration factor for the external bottom bracket torquesensor to calculate the motor power setpoint from assistlevel in the Kunteng-Display, the ADC-Value of the torque signal and the duration between two PAS-interrupts.  

CALIB_REGEN: calibration factor for the strenght of regen

THROTTLE_MIN: ADC-Value for throttle signal at closed throttle (keep a little higher than measured)  

THROTTLE_MAX: ADC-Value for throttle signal at full throttle (keep a little lower than measured)

EXT_TORQUE_MIN: ADC-Value for torque signal with no pressure on the pedal (keep a little higher than measured), only relevant for external BB-Sensor 
 
EXT_TORQUE_MAX: ADC-Value for torque signal with nmaximum pressure on the pedal (keep a little lower than measured), only relevant for external BB-Sensor    

PAS_TIMEOUT: time after that motor stops with pedals at standstill, only relevant for external BB-Sensor  

predefined Display Types:  
#define DISPLAY_TYPE_KUNTENG (1<<1)	// For use with Kunteng LCD Displays  
#define DISPLAY_TYPE_DEBUG (1<<0)       // For ASCII-Output in Debug mode)  

#define P_FACTOR 0.001: P-factor for PI-Control of max voltage at regen  
#define I_FACTOR 0.0001: I-factor for PI-Control of max voltage at regen 


Select display:  
#define DISPLAY_TYPE DISPLAY_TYPE_DEBUG // set the display, you want to use here.  