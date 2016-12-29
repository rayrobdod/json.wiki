A list of self-describing, key-value pair formats

| name	| popularity	| stable?	| human-readable	| single pass readable	| goal	| my interest	|
| ----	| ----	| ----	| ----	| ----	| ----	| ----	|
| [json](http://json.org/)	| dominant	| yes	| yes	| yes	| original flavor	| high	|
| [bson](http://bsonspec.org/)	| low?	| maybe?	| no	| yes	| database	| cbor is better	|
| [cbor](http://tools.ietf.org/html/rfc7049)	| low?	| yes	| no	| yes	| small files; small parser	| high	|
| [yaml](http://yaml.org/)	| very high	| sure	| yes	| ehh?	| more readable json	| medium	|
| [ber-asn1](https://en.wikipedia.org/wiki/X.690#BER_encoding)	| nope	| it's old enough	| ???	| ???	| ???	| none	|
| [toml](https://github.com/toml-lang/toml)	| more parsers than applications (rust-cargo)	| versioned	| yes	| no; array of table format	| simple specification	| medium	|
| [inison](https://github.com/INISON/inison)	| nope	| nope	| yes	| 	| toml w/ tags	| none	|
| [oli](https://oli-lang.github.io/#/)	| nope	| claims to be beta	| yes	| maybe	| ???	| slightly terrified	|
| ini	| very high	| not even documented	| yes	| ???	| something-windows?	| effort...	|
| [MessagePack](http://msgpack.org/)	| medium	| yes	| no	| should be	| small files	| cbor is better	|
| [treeml](http://www.java-gaming.org/topics/treeml-markup-language/37462/view.html)	| nope	| maybe?	| yes	| no: merge duplicate keys	| simpler yaml	| amazed in a root-for-the-underdog sort of way	|
| [hessian](http://hessian.caucho.com/)	| nope	| probably	| no	| no: circular refs	| compact; binary support	| slightly terrified	|
| [cson](https://github.com/bevry/cson)	| overselling themselves	| maybe?	| yes	| should be	| JSON but for CoffeeScript objects.	| none; also, there's no spec…	|
| [cson](https://github.com/lifthrasiir/cson)	| nope	| repo not touched in months	| yes	| should be	| Handwriting json. Formalizes json parser leniencies	| like, if only to allow the json parser to be super-strict	|
| [smile](https://web.archive.org/web/20160709105703/http://wiki.fasterxml.com/SmileFormatSpec)	| Wikipedia page, but otherwise vanished	| 	| no	| 	| 1:1 json-compatible binary format	| cute name; wtf spec	|
| [ubjson](http://ubjson.org/)	| nope	| nope	| no	| yes	| 1:1 json-compatible binary format	| medium	|
| [Named Binary Tag](http://minecraft.gamepedia.com/NBT_format)	| minecraft	| one breaking change in 5+ years	| no	| should be	| something-minecraft?	| low	|
| [ucl](https://github.com/vstakhov/libucl)	| low?	| 	| yes	| no: merge duplicate keys	| ???	| slightly terrified; also the conveniences don't help me	|
| EXI4JSON	| nope	| yes	| no	| yes	| small file size and faster parsing	| W3C is seeing too many nails to use its hammer with	|
| [MSDTP](https://tools.ietf.org/html/rfc713)	| nope	| yes	| no	| should be	| 	| low	|
| [HOCON](https://github.com/typesafehub/config/blob/master/HOCON.md)	| lightbend-play	| ???	| yes	| no: merge duplicate keys AND self-referential substitutions	| human-writable json	| ugh	|
| [Hjson](https://hjson.org/)	| nope	| Maybe	| yes	| should be	| human-writable json	| nice; even has railway diagrams	|
| [json5](http://json5.org/)	| nope	| ???	| yes	| should be	| ~~JSON but for EMCAScript5 objects~~ human-writable json	| I am not okay with this name; also, don't say no new data types then add NaN and Inf	| 
| [lcon](https://github.com/ar-nelson/lcon)	| nope	| repo not touched in years	| technically, yes	| should be	| less-noisy yaml	| There is a little too much inferred syntax here; I'd almost wish they didn't say "all json is valid lcon"	|

<!--
| [ValTree](https://github.com/NatWeiss/ValTree)	| nope	| maybe?	| yes	| yes	| no braces, colons or quotes	| its absurdly simple; keys may have both a data and subkeys	|
| Registration Entries File (*.reg)	| nope	| versioned, at least	| yes	| no: merge duplicate keys	| something-windows?	| keys and values having separate namespaces might be an issue	|
| Comma Separated Values	| dominant	| not even specified	| yes	| yes	| ???	| Technically a tablular-data format, not a key-value format	|
-->
