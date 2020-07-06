After the creation of the object you'll be able to read, write, manually set or get the value, without worrying about the normalization if the two resolutions of the objects are different. Every method has the right controls. Here the public methods, but you can see the file header `AnalogController.h` on `incl` folder for more details.

### setValue
With this method you can set the value. The max value will be considered from the object `AnalogIn` if exists, and its resolution is not equal to `NONE`; else, the max value will be considered he object `AnalogOut`. In example, we consider that `AnalogIn` is set with `BIT8` on resolution:
```c++
controllerLed.setValue(128);
```
Else if the resolution is set to `NONE`, you can set any value at 32 bit.
The only parameter is `int32_t` type and will be the value that will be saved on the object. There is not a return value. Here the complete signature:
```c++
void setValue(int32_t value);
```

### setSpeed
With this method you can set the speed of variation of the value if the device is an encoder, with a value between `MIN_SPEED` and `MAX_SPEED`. Else if is not an encoder, the value will not change. In example:
```c++
controllerLed.setSpeed(5);
```
The only parameter is `uint8_t` type, and there is not a return value. Here the complete signature:
```c++
void setSpeed(uint8_t speed);
```

### getValue
With this method you can get the value stored. In example:
```c++
int value = controllerLed.getValue();
```
There is not parameters, and the return value is `int32_t` type. Here the complete signature:
```c++
int32_t getValue();
```

### getMaxValueIn
With this method you can get the max value that can be read, or `0` if the object `AnalogIn` doesn't exist. In example:
```c++
int maxValueIn = controllerLed.getMaxValueIn();
```
There is not parameters, and the return value is `int32_t ` type. Here the complete signature:
```c++
int32_t getMaxValueIn();
```

### getMaxValueOut
With this method you can get the max value that can be written, or `0` if the object `AnalogOut` doesn't exist. In example:
```c++
unsigned int maxValueOut = controllerLed.getMaxValueOut();
```
There is not parameters, and the return value is `uint16_t` type. Here the complete signature:
```c++
uint16_t getMaxValueOut();
```

### getSpeed
With this method you can get the speed of variation of the value if the device is an encoder. Else if the device is not an encoder, or the object `AnalogIn` doesn't exist, the value will be `0`. In example:
```c++
unsigned short actualSpeed = controllerLed.getSpeed();
```
There is not parameters, and the return value is `uint8_t` type. Here the complete signature:
```c++
uint8_t getSpeed();
```

### readValue
With this method you can read and store the value from a device, with the object `AnalogIn`. In example:
```c++
controllerLed.readValue();
```
There is not parameters and the return value. Here the complete signature:
```c++
void readValue();
```

### writeValue
With this method you can write the value stored to a device, with the object `AnalogOut`. If the value is less than `MIN_VALUE_BIT` or greater of the max value of `AnalogOut`, will be normalized. The return value will be that written, or `0` if `AnalogOut` doesn't exist. In example:
```c++
unsigned short valueWritten = controllerLed.writeValue();
```
There is not parameters, and the return value is `uint16_t` type. Here the complete signature:
```c++
uint16_t writeValue();
```
There is a variant of this method, where you can write a percent of the value stored. In example:
```c++
unsigned short valueWritten = controllerLed.writeValue(50);
```
The only parameter is `double` type. Here the complete signature:
```c++
uint16_t writeValue(double percent);
```

### blink
With this method you can active the blink for `times` in `timeout` milliseconds, with the object `AnalogOut`. In example:
```c++
controllerLed.blink(3, 1000);
```
The first parameter is `uint8_t`, and the second is `uint32_t` type. There is not a return value. Here the complete signature:
```c++
void blink(uint8_t times, uint32_t timeOut);
```