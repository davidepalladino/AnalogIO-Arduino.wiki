After the creation of the object, you'll be able to get the max value can be read. If the device is an encoder, you'll be able get and set the speed of variation of the value in reading. Above all, you can read the value from the device. Here the public methods, but you can see the file header `AnalogIn.h` on `incl` folder for more details.

### setSpeed
With this method you can set the speed of variation of the value if the device is an encoder, with a value between `MIN_SPEED` and `MAX_SPEED`. Else if is not an encoder, the value will not change. In example:
```c++
encoder.setSpeed(5);
```
The only parameter is `uint8_t` type, and there is not a return value. Here the complete signature:
```c++
void setSpeed(uint8_t speed);
```

### getMaxValue
With this method you can get the max value that can be read, or the max possible at 32 bit if the resolution is set to `NONE`. In example:
```c++
int maxValue = device.getMaxValue();
```
Where `device` will be a potentiometer or an encoder. There is not parameters, and the return value is `int32_t` type. Here the complete signature:
```c++
int32_t getMaxValue();
```
### getSpeed
With this method you can get the speed of variation of the value if the device is an encoder. Else if the device is not an encoder, the value will be `0`. In example:
```c++
unsigned short actualSpeed = encoder.getSpeed();
```
There is not parameters, and the return value is `uint8_t` type. Here the complete signature:
```c++
uint8_t getSpeed();
```

### read
With this method you can read the value from a device. There are two methods, one for a potentiometer and other for an encoder. For a potentiometer, in example:
```c++
unsigned int value = potentiometer.read();
```
There is not parameters, and the return value is `uint16_t` type, between `MIN_VALUE_BIT` and max value of resolution. If the device is not a potentiometer, the return value will be `0`. Here the complete signature:
```c++
uint16_t read();
```
For an encoder, in example:
```c++
unsigned int newValue = encoder.read(oldValue);
```
The only parameter is `int32_t` type and will have to be a value where to start. This is because there will be a check according the resolution. If the resolution is set to `NONE` there will be not min and max, therefore none control. The return value is `int32_t` type between `MIN_VALUE_BIT` and max value of resolution (only if it is not set to `NONE`) incremented/decremented according to the speed value. Here the complete signature:
```c++
int32_t read(int32_t value);
```