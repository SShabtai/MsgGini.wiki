Welcome to the MsgGini wiki!

This script translats a C base struct into python's format characters.
The format characters string can be used to translate a binary representation to an ASCII CSV representation.
The format characters string can also be used to translate back an ASCII CSV to binary buffer and then
be store or send over communication channel as part of a message generator application.
This class is utilizing the CppHeaderParser open source and free library to parse the CPP header and
the BinaryReader class to convert it's tags to format characters.

S.
