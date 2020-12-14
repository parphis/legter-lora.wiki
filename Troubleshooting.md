Ezen a lapon a fejlesztés közben talált, és megoldott problémákat sorolom fel.

 1. A REPL nem tud kapcoslódni, és a lopy4 modul 3-4 kék felvillanás után folyamatosan fehéren világít. Telepíteni kellett a _minicom_-ot, és azzal csatlakozni az eszközhöz USB-n keresztül `minicom -D /dev/ttyACM0`. A konzolon CTRL+D, és megjelent a mPython interpreter. Itt pedig
```
import os
os.fsformat('/flash')
import machine
machine.reset()
```
 2. A lopy4 modul működik a LED alapján, de a REPL mégsem tud kapcoslódni => `adduser $USER dialout`. Itt a $USER az, aki az Atom-ot indította.
 3. Hogy a lopy4 és a Dragino GPS HAT tudjon adni/venni egymástól LoRa RAW üzeneteket, ahhoz fontos, hogy a két eszköz pontosan ugyanazon a frekvencián és ugyanazon a SpredFactor-on legyenek üzemeltetve. És még egy fontos beállítása van: a lopy4 modulon, amikor a LORA példányosítás történik, a `public` paramétert `False`-ra kell állítani. Ennek `True` értéket olyasmit csinál, hogy több frekvencia csatornán is próbál az eszköz kommunikálni attól függetlenül, hogy mi van beállítva a `frequency` paraméterben, mivel alapértelmezetten a LoRaWAN szabvány szerint működik.
 4. A Dragino GPS HAT GPS modul eléréséhez fontos, hogy a `raspi-config` menüjében beállítsuk a következőket: 
    * `sudo raspi-config`
    * `3 Interface Options`
    * `P6 Serial Port`
    * `Would you like a login shell to be accessible over serial?` => _No_
    * `Would you like the serial port hardware to be enabled?`     => _Yes_
 Más beállításokkal a GPS modul vagy nem lesz elérhető, vagy össze - vissza jelennek meg a soros kimeneten az adatai, és a `gpsd` és a `cgps` sem fog működni.