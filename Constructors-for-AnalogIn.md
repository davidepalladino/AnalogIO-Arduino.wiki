AnalogIn is a class of AnalogIO that allows to read from an analog input, like an potentiometer, or from a digital input, like an encoder. With this class you can specify the device and the resolution of reading. You can create and initialize the object with four different constructors: two of them for the potentiometer, the other two for the encoder.
You can see the file header `AnalogIn.h` on `incl` folder for more details.

## Constructors for the potentiometer
### First constructor
The first constructor assigns the analog pin of the potentiometer, where the value will be read. In example:
```c++
AnalogIn potentiometer(A0);
```
The only parameter is `uint8_t` type. By default, the resolution of reading will be `BIT10`. Here the complete signature:
```c++
AnalogIn(uint8_t pin);
```

### Second constructor
The second constructor adds the resolution of reading. In example:
```c++
AnalogIn potentiometer(A0, BIT8);
```
The second parameter is `resolution_t` type and the value must be between `BIT4`, `BIT6`, `BIT8`, `BIT10` and `BIT12`. The last resolution, `BIT12`, is only for boards DUE, ZERO or MKR family. If you try to set it with a different board, the resolution will be `BIT10`. There is an other constant, `BIT12`, reserved for encoder's device; if you try to set it, the resolution will be `BIT10`. Here the complete signature:
```c++
AnalogIn(uint8_t pin, resolution_t resolution);
```

## Constructors for the encoder
### First constructor
The first constructor assigns the first and second digital pin of the encoder, where the value will be read. In example:
```c++
AnalogIn encoder(2, 3);
```
The first and second parameters are `uint8_t` type. By default, the resolution of reading will be `BIT10`. Moreover, will be called "pinMode" in `INPUT` mode. Here the complete signature:
```c++
AnalogIn(uint8_t pinA, uint8_t pinB);
```

### Second constructor
The second constructor adds the resolution of reading. In example:
```c++
AnalogIn encoder(2, 3, BIT8);
```
The second parameter is `resolution_t` type and the value must be between `NONE`, `BIT4`, `BIT6`, `BIT8`, `BIT10` and `BIT12`. If you set `NONE`, the max value will be `1` to indicate a movement to right, or increase ; `-1` to left, or decrease. Moreover, will be called "pinMode" in `INPUT` mode. Here the complete signature:
```c++
AnalogIn(uint8_t pinA, uint8_t pinB, resolution_t resolution);
```