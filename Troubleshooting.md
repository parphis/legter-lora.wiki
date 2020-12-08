Ezen a lapon a fejlesztés közben talált, és megoldott problémákat sorolom fel.

 1. A REPL nem tud kapcoslódni, és a lopy4 modul 3-4 kék felvillanás után folyamatosan fehéren világít. Telepíteni kellett a _minicom_-ot, és azzal csatlakozni az eszközhöz USB-n keresztül `minicom -D /dev/ttyACM0`. A konzolon CTRL+D, és megjelent a mPython interpreter. Itt pedig
```
import os
os.fsformat('/flash')
import machine
machine.reset()
```
 2. A lopy4 modul működik a LED alapján, de a REPL mégsem tud kapcoslódni => `adduser $USER dialout`. Itt a $USER az, aki az Atom-ot indította.