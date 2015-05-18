# StringStorage
## A String parser

StringStorage is a parser for storing several variables in one string.

I ran across a limitation in the in-game programming for Space Engineers, where I realized that variables are not persistent between executions. This led to a realization that there is indeed a persistent variable, namely a string named "Storage".

In my quest to enable more powerful scripting in-game, I made this parser program. It uses string operations for storing several variables in a single string, with methods for managing these variables.

Version 1.0 will be partially optimized, with a hashtable-buffered Read method able to perform 100k unique reads in under 0.02 seconds. The intention is to publish the code and subsequently work on optimizing the rest of the methods, like Update and Remove, to also be buffered.

The code will be available here in uncompressed form, however code intended for application in-game will be compressed, since there is a character limit for the in-game console. I'll set up separate branches for each, along with documentation in the wiki in case anyone would like to have some "proper" documentation. The compressed code will not have any comments. I intend to build documentation on the uncompressed code once it is completely optimized.

## Documentation

First a quick intro: in order to use the parser there are three prerequisites:

1. A field named ReadBuffer of type Dictionary<string,string> needs to exist in the script, along with two constant characters, D_D_DELIM and ID_D_DELIM.
2. The methods Disassemble(string) and Assemble(string[,]) need to be pasted into the script.
3. This parser takes only strings as input. However, most primitive data types have a ToString() method which can be used to convert from primitive to string, along with Convert.{insert primitive box class here}() available for converting back.

## Methods

Here follows an explanation of what the methods in the parser do:

### private string[,] Disassemble(string d)

Used to disassemble the string containing all the data. This method uses the variables D_D_DELIM and ID_D_DELIM to split the string into id-data pairs and split the id from the data. The return type is a 2-dimensional array, however this may be subject to change. This is a required method as it is used by the other methods.

### private string Assemble(string[,] da)

This does the exact opposite of Disassemble. It takes a 2-dimensional array (may also be subject to change) and reconstructs a parsed string containing the data. This is a required method as it is used by the other methods.

### private void Store(string id, string data)

Stores data under a given id. This method appends new data along with the delimiters.

### private stringRead(string id)

Returns the data connected to the passed id. The reading operation reads only from the ReadBuffer. There may be an unbuffered version included later on.

### private bool Update(string id, string data)

Finds data with the given id and replaces its data with the one passed.

### private string Retrieve(string id)

Returns the data associated with the passed id, and also removes the entry from storage.

### private void Remove(string id)

Removes the data associated with the passed id.
