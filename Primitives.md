| 	| String	| Number	| null	| Boolean	| datetime	| bytestr	| tagged	| reference	|
| ---	| ---	| ---	| ---	| ---	| ---	| ---	| ---	| ---	|
| json	| yes	| yes	| yes	| yes	| no	| no	| no	| no	|
| bson	| yes	| yes	| yes	| yes	| yes	| yes	| no	| no	|
| cbor	| yes	| yes	| yes	| yes	| [1]	| yes	| [5]	| [4]	|
| yaml	| yes	| yes	| yes	| yes	| [2]	| [3]	| [6]	| 	|
| ber-ans1	| yes	| yes	| yes	| yes	| yes	| yes	| [7]	| no	|
| toml 0.4	| yes	| yes	| no	| yes	| yes	| no	| no	| no	|

## Notes
* [1] - tagged value with tag 0 or 1
* [2] - tagged value with tag tag:yaml.org,2002:timestamp 
* [3] - tagged value with tag tag:yaml.org,2002:binary
* [4] - tagged value 256/25 (string) or 28/29 (any; semantic)
* [5] - integer with central registry
* [6] - uri
* [7] - integer; some specified as e.g. Int, String, but no registry for other values.


datetime - Java 8's time library, probably. When I admit that Java 7 is way eol.
