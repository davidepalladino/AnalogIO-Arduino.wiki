After the creation of the object, you'll be able to get the max value can be written. Above all, you can write the value to the device. Here the public methods, but you can see the file header `AnalogOut.h` on `incl` folder for more details.

### getMaxValue
With this method you can get the max value that can be written. In example:
```c++
unsigned int maxValue = led.getMaxValue();
```
There is not parameters, and the return value is `uint16_t` type. Here the complete signature:
```c++
uint16_t getMaxValue();
```

### write
With this method you can write the value to a device. In example:
```c++
unsigned short valueWritten = led.write(58);
```
The only parameter is `uint16_t` type and will be the value that will have to be written. There return value is the value written. Here the complete signature:
```c++
uint16_t write(uint16_t value);
```