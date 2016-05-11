# EEPROM Flatfile Database wiki!


## Introduction
This project implements a flatfile database using the EEPROM Memory for use in embedded systems to store non volatile data. This project demonstrates how a flatfile structure can be used for this purpose and provides APIs.

## Files
1.  `porting.h`
  
     This file defines some #defines for storage class specifiers which will be useful to port on different compilers.

2.  'datatypes.h`

     This file defines typedefs for various datatypes which can be used for porting on different compilers.

3.  `database.h`

     This file defines the flat file structures to be used in the database.

4. `EEPROM_Mapping.h`

    This file defines the EEPROM PAGESIZE and PAGECOUNT macros. It also provides an common EEPROM read/write API.





