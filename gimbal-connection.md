# setValue24
This sets a 24 bit integer in the packet
This uses a little endian order
    This puts the least significatant byte at lowest address 
so if 300 (0x12C) is the value
line one equals 44 (2c)
this is because 300 in binary is 
100101100
and then 0xff in binary is
11111111
100101100 + 11111111 = 000101100 (44 or 0x2c)
so again 300 (0x12c) is the value
line 2 equals 1 
this is because 300 in binary is 
100101100
and then 0xff00 in binary is
1111111100000000
100101100 + 1111111100000000 = 0000000100000000
then it is shifted 8 bits to the right 
so you end up with 
0000000000000001 (1)
Line three is roughly the same just different numbers 
this is uesful for when we must pass integer values
excerpt form the manual posted on the slack 
"integer values should be passed and received as 16-bit signed two's-complement little endian
integers simply split between two bytes"
What I dont understand is that i dont understand is that line 3 makes the value a 24 bit number
The short in the java method typecasts the value to a 16 bit 2s complement integer 
After looking around there is a struct module in python 
we can make a short little endian value with     

`value = struct.unpack("<h", s)`


`def setValue24(data, index, value):`    
`    data[index] = (value & 0xFF) # line one`     
`    data[index + 1] = ((value & 0xFF00) >> 8) # line two`     
`    data[index + 2] = ((value & 0xFF0000) >> 16) # line three`    
`    return data`