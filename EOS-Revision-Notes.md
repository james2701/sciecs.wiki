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

# 7 Validation and Verification

## Validation

**Validation** is automatically done by program to ensure **reasonable** data is input.

- range check
  - check numeric value is in between upper and lower bound
  - e.g. check student mark input is between 0 and 100
- length checks
  - check how many characters the input has 
    - require an exact length, e.g. Chinese phone number require a length of 11
    - require length inside a range, e.g. family name could be between 2 and 30 characters.
- type checks
  - check the input is of a given data type
    - e.g. number of brothers and sisters should be integer
- presence checks
  - check the input is not empty
- format checks
  - check the input is in a given format, e.g. student number in scie start with a letter 's', follow by 5 numbers, a valid example is s23333
- check digits
  - use the last digit to confirm the whole sequence is correct
  - a example is ISBN, covered in other chapter

## Verification

**Verification** is used to ensure the input is accurately entered. It requires the effort of the user.

- Screen/visual check
  - let the user to look at the input to make sure it is correct.
  - e.g. in wechat when you enter the amount of transfer, the amount pop up on the screen and let you check it again before you proceed.
- double entry
  - let the user input twice, and check if the inputs are the same
  - e.g. let the user input password twice when create an account.
  