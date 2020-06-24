`AnalogOut` is a class of AnalogIO that allows to write a value on digital output, exactly on PWM pin. With this class you can specify the resolution of writing. You can create and initialize the object with two different constructors. For more details, see the file header `AnalogOut.h` on `incl` folder.

### First constructor
The first constructor assigns the digital pin, where the value will be written. In example:
```c++
AnalogOut led(5);
```
The only parameter is `uint8_t` type. By default, the resolution of reading will be `BIT10`. Here the complete signature:
```c++
AnalogOut(uint8_t pin);
```

### Second constructor
The second constructor adds the resolution of writing. In example:
```c++
AnalogOut led(5, BIT6);
```
The second parameter is `resolution_t` type and the value must be between `BIT4`, `BIT6`, `BIT8`, `BIT10` and `BIT12`. The last two resolutions, `BIT10` and `BIT12`, is only for boards DUE, ZERO or MKR family. If you try to set it with a different board, the resolution will be `BIT8`. There is an other constant, `NULL`, reserved for encoder's device and `AnalogIn` class; if you try to set it, the resolution will be `BIT8`. Here the complete signature:
```c++
AnalogOut(uint8_t pin, resolution_t);
```