# Flatfile database structure

The eeprom memory layout is structured in the following manner. On the leftmost side is the birds eye view. As we move towards the right, each structure and sub structures are portrayed.

![Flatfile Layout](https://github.com/Mrunmoy/EEPROM_Database/blob/master/img/MydrawingStack.png)

* Product Information

    This structure stores the device product identification. I have defined four codes as an example, it can be customized as required. For example: `PC0` can be the product family - lets say `Routers`. `PC1` can be product category/type within the family - lets say `Wifi` or `Wired` so on and so forth. Assign values to these types and full them in the PC#s.

* Shared Data

    This structure stores information which can be shared between your bootloader and application code:- 
    1. Boot mode switches

       These switches can be used to set the boot mode, for example, boot from USB, or Serial, or Flash or RAM, etc.

    2. Boot Information

       This structure stores information about the boot specifically. For example boot revision, whether boot was initiated from application code, whether to self check boot code for checksum, and valid signature address, etc. Use what you need, remove others.

    3. Application Information

       This structure stores similar information about application code.

* Database Signature

    This flag indicates if the database was blank when the device was powered ON. If so, the database will self initialize to factory defaults. On subsequent boot ups, this flag will remain valid. This flag can be used to reload factory defaults into the eeprom by simply erasing this flag.


* Sensor Data

    This is an array of structures to store sensor data. As an example, only four sensor slots are defined and for each slot- an address, detection flag, datetimestamp and value is stored here.