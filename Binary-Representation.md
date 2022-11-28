# 1 Data representation

## 1.1 Number systems

- how and why computers use binary to represent all forms of data
  - Any form of data needs to be converted to binary to be processed by a computer
  - Data is processed using logic gates and stored in registers
  - Computer can only process logic data that has only two values, 0 and 1.

- denary, binary and hexadecimal number systems
  - Denary is a base 10 system, uses digits 0-9, unit increase by power of 10
  - Binary is a base 2 system, uses 0 and 1, unit increase by power of 2
  - Hexadecimal is a base 16 system, uses 16 characters 0-F, unit increase by power of 16

- conversion between binary, denary and hexadecimal
  - for conversion between binary and hexadecimal, convert 4 binary bits to one hexadecimal
  - for conversion from bin/hex to denary, multiply each digit by its powered value in the table
  - for conversion from denary to bin/hex, use a power table or successive division method

- how and why hexadecimal is used as a beneficial method of data representation
  - Area of use: IP address, MAC address, Colour Code in HTML/CSS, error code, memory address
  - Hexadecimal is easier for humans to understand than binary, as it is a shorter representation of the binary, easier to identify if two values are the same by human.

- Binary addition

- Overflow
  - A computer or a device has a predefined limit that it can represent or store
  - An overflow error occurs when a value outside this limit should be returned
  - for 8-bit register the limit is 255

- Logical shift
  - Bits shifted from the end of the register are lost and zeros are shifted in at the opposite end of the register
  - The positive binary integer is multiplied or divided according to the shift performed
  - The most significant bit(s) or least significant bit(s) are lost, when 1s is shifted out from left, overflow occurs and the value become incorrect

- Twos Complement
  - conversion between positive/negative denary and twos complement binary
  