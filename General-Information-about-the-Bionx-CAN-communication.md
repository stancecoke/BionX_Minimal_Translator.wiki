The Baudrate for communication is 125kBits.

Bionx CAN messages follow a simple format:

There are two operations: read register (=request the register value from the motor) and write register.

The format of a read request message is: 
`[ID, 0x02 (length), 0x00, <register>]`, where ID is the ID of the motor (0x20, see CAN-Registers.h)
to which the motor replies with:
`[ID, 0x04 (length), 0x00, <register>, <value high byte>, <value low byte>]`, where ID is the ID of the Console (0x08)(to which the message is adressed)

to write a register the format is:
`[ID, 0x04 (length), 0x00, <register>, <value high byte>, <value low byte>]`

The most important register is 0x09 (REG_MOTOR_ASSIST_LEVEL), this sets the motor torque.
It is a 16 bit **signed** integer. Negative values cause regenerative breaking. The allowed values range from -63 (max. breaking) to 63 (max torque).
In the original system this value gets set every 50ms. (After a certain (short) time without any input on this register, the motor will default to 0, probably as a failsafe.)
For whatever reason in the orignal system the meassage setting this register gets send twice each time...

On of most important registers to read is 0x21 (REG_MOTOR_TORQUE_GAUGE_VALUE). This provides the value if the intertal torque gauge. Keep in mind that this value is already differenciated (-> if you keep constant pressure on the pedal it will go back to 0).
In the orignal system this value is also read every 50ms.

All registers are documented in CAN-Registers.h