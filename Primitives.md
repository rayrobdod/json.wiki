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

## Questions
* datetime - Java 8's time library? Would need to admit that Java 7 is End-Of-Life first.
* Is bytestr the same thing as an array of bytes? ubjson seems to think so.
