The primitive/scalar values defined by various formats

| 	| String	| Real Number	| NaN/Inf	| null	| Boolean	| datetime	| bytestr	| tagged	| reference	|
| ---	| ---	| ---	| ---	| ---	| ---	| ---	| ---	| ---	| ---	|
| json	| yes	| yes	| no [8]	| yes	| yes	| no	| no	| no	| no	|
| bson	| yes	| yes	| implicitly yes	| yes	| yes	| yes	| yes	| no	| no	|
| cbor	| yes	| yes	| yes	| yes	| yes	| [1]	| yes	| [5]	| [4]	|
| yaml	| yes	| yes	| yes	| yes	| yes	| [2]	| [3]	| [6]	| yes	|
| ber-ans1	| yes	| yes	| ???	| yes	| yes	| yes	| yes	| [7]	| no	|
| toml 0.4	| yes	| yes	| no	| no	| yes	| yes	| no	| no	| no	|
| msdtp	| [9]	| [10]	| no	| yes [11]	| yes	| no	| yes	| [12]	| b-REPEAT	|
| Bencode	| no	| [10]	| no	| no	| no	| no	| yes	| no	| no	|
| Amazon Ion	| yes [14]	| yes	| yes	| yes [13]	| yes	| yes	| yes [16]	| [15]	| no	|
| RustON	| yes [18]	| yes	| no	| no	| yes	| no	| no	| [17]	| no	|
| SAN	| yes	| yes	| yes	| no	| yes	| no	| no	| no	| no	|

## Notes
* [1] - tagged value with tag 0 or 1
* [2] - tagged value with tag tag:yaml.org,2002:timestamp 
* [3] - tagged value with tag tag:yaml.org,2002:binary
* [4] - tagged value 256/25 (string) or 28/29 (any; semantic)
* [5] - integer with central registry
* [6] - uri
* [7] - integer; some specified as e.g. Int, String, but no registry for other values.
* [8] - ubjson says "Infinity is represented as null"
* [9] - treated as identical to a sequence of characters; also ASCII not UNICODE
* [10] - only supports integers
* [11] - called EMPTY
* [12] - int or string; entirely application-defined
* [13] - typed nulls. TYPED NULLS. What is an application supposed to do with a typed null that it wouldn't do with a plain null?
* [14] - Strings and Symbols are semantically identical, but because of 1:1 requirement are represented separately even in Text Ion
* [15] - symbol; entirely application-defined
* [16] - Blob and Clob are semantically identical, but because of 1:1 requirement are represented separately even in Binary Ion
* [17] - it calls these "Structs" because it doesn't realize that a serialization format is, almost by definition, not type safe
* [18] - includes a separate type for single characters

## Questions
* datetime - Java 8's time library? Would need to admit that Java 7 is End-Of-Life first.
* Is bytestr the same thing as an array of bytes? ubjson seems to think so.
