`AnalogController` is a class controller of AnalogIO that allows to manage an object `AnalogIn` and/or an object `AnalogOut`. Indeed you can read, write, manually set or get the value, without worrying about the normalization if the two resolutions of the objects are different. Every method has the right controls. If you want to use this class, initially you will have to create the rispective object `AnalogIn` and/or `AnalogOut`. You can create and initialize the object with one constructor. For more details, see the file header `AnalogController.h` on `incl` folder.

The only constructor assigns the pointers to the objects. In example:
```c++
AnalogController controllerLed(&encoder, &led);
```
The first parameter is `AnalogIn` pointer type; the second is `AnalogOut` pointer type. Don't forget to precede the name of the object with the address-of operator, that is `&`. If you don't want to use an object `AnalogIn` or `AnalogOut`, you can put a `NULL` pointer. In example:
```c++
AnalogController controllerLed(NULL, &led);
```
or:
```c++
AnalogController controllerLed(&encoder, NULL);
```