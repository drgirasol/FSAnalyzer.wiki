## **[ABIF File Format (*.ab1 *.fsa)](https://drive.google.com/open?id=0B1c6Mw2d0xiIa2dwejYzaGFqaDA)**
The ab1 file is a file type produced by Data Collection software generating sequencing data, with the extension ".ab1". The fsa file is a file type produced by Data Collection software generating fragment analysis data, with the extension ".fsa". Both the ab1 and fsa files use the ABIF file format.<br> <br>
The ABIF file format specifies the general rules on how the file is constructed, and therefore the rules on how it can be read. Elements of data stored in the file are associated with tags, which are analogous to the keys in a (key, value) mapping.<br><br>
The ABIF file format by itself does not specify the schema for the ab1 and fsa files, i.e. which tags are written and when. These schema are specific to the instrument and software version which created the file.<br><br>
The ABIF file format is a binary file format for storing data. Elements of data stored in the file are associated with tags, which are analogous to the keys in a (key, value) mapping.<br><br>
The ABIF format can accommodate a moderate number (<1000) of heterogeneous data items. A data item can be a scalar value or an array. The basic data types are 8, 16, and 32 bit integers, 32 bit floating-point values, and ASCII characters. There are also two compound data types: date and time. The data type of each item is identified by an element type code.<br><br>
Each data item is uniquely identified (tagged) within a file by a tag name and a tag number. The tag name and tag number are stored internally as 32-bit integers; the tag name is intended to be defined as a string of four 8-bit ASCII characters stored in big-endian order. For example, the tag named ABCD is represented by the hex value 0x41424344. The ABIF format also includes a directory of all the tagged data elements that are contained in a particular file.<br><br>
## Detailed structure of the ABIF file
The file consists of three logical parts:<br>
    * Header<br>
    * Directory<br>
    * Data<br>

### Header
The header area is a 128-byte area at the beginning of the file.<br>
    * File Signature - The first four bytes of the file are the ASCII codes for A, B, I, F. <br>
Your implementations should check these bytes to verify that a file's format is ABIF. <br>
    * Version Number - The next two bytes comprise a 16-bit integer corresponding to the version number of
the format. <br>
    * Directory entry structure - The next 28 bytes comprise a single directory entry structure that points to the directory. <br>
A directory entry is a packed structure (no padding bytes) of the following form:<br>
``struct DirEntry{``<br>
``SInt32 name; //tag name``<br>
``SInt32 number; //tag number``<br>
``SInt16 elementtype; //element type code``<br>
``SInt16 elementsize; //size in bytes of one element``<br>
``SInt32 numelements; //number of elements in item``<br>
``SInt32 datasize; //size in bytes of item``<br>
``SInt32 dataoffset; //item's data, or offset in file``<br>
``SInt32 datahandle; //reserved``<br>
``}``<br><br>
The DirEntry Structure is shown schematically below.<br><br>
![](http://puu.sh/r2DNS/b1ace9ccd6.png)

### Directory
The directory is located at the offset specified in the header, and consists of an array of directory entries. <br>
![](http://puu.sh/r2E2D/778f8e7416.png)
<br><br>
### Data<br>
Each 28-byte entry consists of the following fields: <br>
**Name** (SInt32 name; // tag name)<br>
The name field is defined as an integer but this field should be treated as an array of four 8-bit ASCII characters. Use printable ASCII characters in the range 0x21 to 0x7E, and it is appropriate to use an mnemonic abbreviation that is descriptive of the data item.<br><br>
**Tag number** (SInt32 number; // tag number)<br>
The tag number field can be any signed 32-bit integer, but it is customary to use positive values only, beginning with 1. It is also customary to use values less than 1000. <br><br>
**Element type** (SInt16 elementtype; // element type code)<br>
The elementtype indicates the type of data contained in the data item.<br><br>
**Element size** (SInt16 elementsize; // size in bytes of one element)<br>
For all supported data types, the elementsize field is redundant, since the element size for each type is uniquely defined by the specification. <br>
Implementations should neither make this field available to client software nor allow client software to set this value. <br><br>
**Number of elements** (SInt32 numelements; // number of elements in item)<br>
The numelements field gives the number of elements in the data item. Note that for the string types, an "element" is an individual character, not the string itself.<br><br>
**Item's size** (SInt32 datasize; // size in bytes of item)<br>
The datasize field gives the number of bytes in the data item.<br><br>
**Offset to item's location** (SInt32 dataoffset; // item's data, or offset infile)<br>
For data items of size greater than 4 bytes, the dataoffset field contains the offset to the data in the file. Otherwise the dataoffset field contains the data item itself. In this case, the data bytes are stored beginning at the high-order byte of the 32-bit field.<br><br>
**Data handle** (SInt32 datahandle; // reserved)<br>
Your implementation should ignore the datahandle field on input.<br>
<br><br>
## Matlab Functions
<br>
[fopen](http://de.mathworks.com/help/matlab/ref/fopen.html)<br>
**``fileID = fopen(filename)``**<br>
"Open file, or obtain information about open files"<br>
fileID = fopen(filename) <br>
Opens the file, filename, for binary read access, and returns an integer file identifier equal to or greater than 3. MATLAB® reserves file identifiers 0, 1, and 2 for standard input, standard output (the screen), and standard error, respectively.
If fopen cannot open the file, then fileID is -1.<br>
<br>
<br>
[fclose](http://de.mathworks.com/help/matlab/ref/fclose.html)<br>
**``fclose(fileID)``**<br>
"Close one or all open files"<br>
fclose(fileID) <br>
Closes an open file. fileID is an integer file identifier obtained from fopen.<br>
<br>
<br>
[fread](http://de.mathworks.com/help/matlab/ref/fread.html)<br>
**``A = fread(fileID,machinefmt,precision)``**<br>
"Read data from binary file"<br>
A = fread(fileID) <br>
Reads data from an open binary file into column vector A and positions the file pointer at the end-of-file marker. The binary file is indicated by the file identifier, fileID. Use fopen to open the file and obtain the fileID value. When you finish reading, close the file by calling fclose(fileID).<br>
_ = fread(_____,machinefmt) <br>
Additionally specifies the order for reading bytes or bits in the file.<br>
Used parameter:<br>
'b' > [Big-endian ordering](https://en.wikipedia.org/wiki/Endianness)  <br>
_ = fread(____,____,precision) <br>
Interprets values in the file according to the form and size described by precision.<br>
Used parameter:<br>
'ubit1' > Integers, unsigned "ubitn" 1 ≤ n ≤ 64<br>
<br>
<br>
[double](http://de.mathworks.com/help/matlab/ref/double.html)<br>
**``double(x)``**<br>
"Convert to double precision"<br>
double(x) <br>
Returns the double-precision value for X. If X is already a double-precision array, double has no effect.<br>
<br>
<br>
[char](http://de.mathworks.com/help/matlab/ref/char.html)<br>
**``S = char(A)``**<br>
"Convert to character array"<br>
S = char(A) <br>
Converts array A into a character array, if A is a numeric array, then char converts numbers into characters. Valid numeric values range from 0 to 65535 and correspond to Unicode® code units. Values from 0 to 127 also correspond to 7-bit ASCII characters.<br>
<br>
<br>
[strcmp](http://de.mathworks.com/help/matlab/ref/strcmp.html)<br>
**``tf = strcmp(s1,s2)``**<br>
"Compare strings"<br>
tf = strcmp(s1,s2) <br>
Compares s1 and s2 and returns 1 (true) if the two are identical. Otherwise, strcmp returns 0 (false). Text is considered identical if the size and content of each are the same. The return result, tf, is of data type logical.<br>
<br>
<br>
[uint16](http://de.mathworks.com/help/matlab/ref/uint16.html)<br>
**``intArray = uint16(array)``**<br>
"Convert to 16-bit unsigned integer"<br>
intArray = uint16(array) <br>
Converts the elements of an array into unsigned 16-bit (2-byte) integers of class uint16.<br>
<br>
<br>
[typecast](http://de.mathworks.com/help/matlab/ref/typecast.html)<br>
**``Y = typecast(X, type)``**<br>
"Convert data types without changing underlying data"<br>
Y = typecast(X, type) <br>
Converts a numeric value in X to the data type specified by type. Input X must be a full, noncomplex, numeric scalar or vector.<br>
Used parameter:<br>
'uint16' > unsigned 16-bit integer<br>
<br>
<br>
[numelements](http://de.mathworks.com/help/nnet/ref/numelements.html)<br>
**``numelements(x)``**<br>
"Number of elements in neural network data"<br>
numelements(x) takes neural network data x in matrix or cell array form, and returns the number of elements in each signal.<br>
<br>
<br>
-
Since all in-built functions in matlab for converting bytes into decimals are very slow, considering that a multiple conversion from numbers to strings and backwards is needed. An own function is introduced. Since addition is the fastest possible operation it is used to calculate the value of each byte.<br>
[Bit Shift](https://en.wikipedia.org/wiki/Bitwise_operation#Bit_shifts)<br>
**``[ intval ] = b2d( x )``**<br>
"Bitwise shifting summary operation to calculate the decimal value of a variable number of bits"<br>
[ intval ] = b2d( x )<br>
Converts an array *X* of numbers in any form. (however it's not rational to use arrays in other form than 2^n)<br>
<br>
<br>
## Procedure
1. Read file contents
    * Open file and read content of file in binaries
2. Verify file format ('ABIF') and extract version number of processing machine
3. Extract dataoffset for directories
4. Read and save necessary data from FSA-File (dyedata, dyenames, data size)