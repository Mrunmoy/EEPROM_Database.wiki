# EEPROM Flatfile Database wiki!


## Introduction
This project implements a [flatfile](https://en.wikipedia.org/wiki/Flat_file_database) database using the EEPROM Memory for use in embedded systems to store non volatile data. This project demonstrates how a [flatfile structure](https://github.com/Mrunmoy/EEPROM_Database/wiki/Flatfile-Structure) can be used for this purpose and provide APIs for using the flatfile. In this example, I have tried to assemble a flat file structure which can be used in an embedded product to store non volatile product information, share information between bootloader and application as well as store non volatile sensor data.

## Files
1.  `porting.h`
  
     This file defines some #defines for storage class specifiers which will be useful to port on different compilers.

2.  'datatypes.h`

     This file defines typedefs for various datatypes which can be used for porting on different compilers.

3.  `database.h`

     This file defines the [flatfile structure](https://github.com/Mrunmoy/EEPROM_Database/wiki/Flatfile-Structure) to be used in the database.

4. `EEPROM_Mapping.h`

    This file defines the EEPROM PAGESIZE and PAGECOUNT macros. It also provides an common EEPROM read/write API.

5. `database.c`

    This file implements the following database APIs:-
    * `ReinitFactorySettings()`
    * `DB_ZeroFillEE()`
    * `DB_Initialize()`
    * `DB_ReadWriteBootInfo()`
    * `DB_ReadWriteAppInfo()`
    * `DB_ReadWriteProductInfo()`
    * `DB_ReadWriteDatabaseSignature()`
    * `DB_ReadWriteSensorInfo()`

6. `EEPROM_Mapping.c`

    This file implements the generic EEPROM Read-Write API `EE_ReadWrite()`. It also implements EEPROM Page Read/Write Routines and finally the low-level EEPROM Read/Write Memory routine. The low-level `EEPROM_Read()/EePROM_Write()` routines must be modified to call the actual low-level EEPROM Read/Write driver functions. In this case, we are using RAM to simulate and test the higher level APIs.
 
7. `factory_defaults.c`

    This file implements the `ReinitFactorySettings()` API for re initializing the EEPROM Flat file database with Factory Defaults. You can modify this to include any Factory Default Settings here.

8. `test.c`

    This file implements sample functions to test and demonstrate the use of the EEPROM APIs.