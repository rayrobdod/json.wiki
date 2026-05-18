A list of self-describing, key-value pair formats.

This strives to lists all known formats in the category, whether I have any interest in implementing them or not.

| name	| popularity	| stable?	| human-readable	| single pass readable	| goal	| my interest	|
| ----	| ----	| ----	| ----	| ----	| ----	| ----	|
| [json](http://json.org/)	| dominant	| yes	| yes	| yes	| original flavor	| high	|
| [bson](http://bsonspec.org/)	| MongoDB	| maybe?	| no	| yes	| database	| cbor is better	|
| [cbor](http://tools.ietf.org/html/rfc7049)	| many implementations, but no users	| yes	| no	| yes	| small files; small parser	| high	|
| [yaml](http://yaml.org/)	| very high	| sure	| yes	| ehh?	| more readable json	| effort…	|
| [ber-asn1](https://en.wikipedia.org/wiki/X.690#BER_encoding)	| nope	| it's old enough	| ???	| ???	| ???	| none	|
| [toml](https://github.com/toml-lang/toml)	| many implementations, but one user (rust-cargo)	| versioned	| yes	| no; array of table format	| simple specification	| medium	|
| [inison](https://github.com/INISON/inison)	| nope	| nope	| yes	| 	| toml w/ tags	| none	|
| [oli](https://oli-lang.github.io/#/)	| nope	| claims to be beta	| yes	| maybe	| ???	| slightly terrified	|
| ini	| Windows	| not even documented	| yes	| ???	| something-windows?	| effort…	|
| [MessagePack](http://msgpack.org/)	| medium (tpp-api)	| yes	| no	| should be	| small files	| cbor is better	|
| [treeml](http://www.java-gaming.org/topics/treeml-markup-language/37462/view.html)	| nope	| maybe?	| yes	| no: merge duplicate keys	| simpler yaml	| root-for-the-underdog	|
| [hessian](http://hessian.caucho.com/)	| nope	| probably	| no	| no: circular refs	| compact; binary support	| slightly terrified	|
| [cson](https://github.com/bevry/cson) (Coffee)	| overselling themselves	| maybe?	| yes	| should be	| JSON but for CoffeeScript objects.	| none	|
| [cson](https://github.com/lifthrasiir/cson) (Cursive)	| nope	| repo not touched in months	| yes	| should be	| human-writable json	| medium	|
| [smile](https://web.archive.org/web/20160709105703/http://wiki.fasterxml.com/SmileFormatSpec)	| Wikipedia page, but otherwise vanished	| 	| no	| 	| 1:1 json-compatible binary format	| cute name; wtf spec	|
| [ubjson](http://ubjson.org/)	| nope	| nope	| no	| yes	| 1:1 json-compatible binary format	| seems simple	|
| [Named Binary Tag](http://minecraft.gamepedia.com/NBT_format)	| minecraft	| one breaking change in 5+ years	| no	| should be	| something-minecraft?	| low	|
| [ucl](https://github.com/vstakhov/libucl)	| low?	| 	| yes	| no: merge duplicate keys	| ???	| slightly terrified	|
| EXI4JSON	| nope	| yes	| no	| yes	| small file size and faster parsing	| ugh	|
| [MSDTP](https://tools.ietf.org/html/rfc713)	| nope	| yes	| no	| should be	| 	| low	|
| [HOCON](https://github.com/typesafehub/config/blob/master/HOCON.md)	| lightbend-play	| ???	| yes	| no: merge duplicate keys AND self-referential substitutions	| human-writable json	| ugh	|
| [Hjson](https://hjson.org/)	| nope	| Maybe	| yes	| should be	| human-writable json	| medium	|
| [json5](http://json5.org/)	| nope	| ???	| yes	| should be	| human-writable json	| LIARS	|
| [lcon](https://github.com/ar-nelson/lcon)	| nope	| repo not touched in years	| technically, yes	| should be	| less-noisy yaml	| disapointing	|
| Bencode	| BitTorrent	| 	| no	| read-only; keys must be sorted	| terse dictionary format	| seems simple	|
| [Amazon Ion Text](https://amznlabs.github.io/ion-docs/)	| nope	| 	| yes	| should be	| rapid prototyping; Ion Binary transcodable	| none	|
| [Amazon Ion Binary](https://amznlabs.github.io/ion-docs/)	| nope	| 	| no	| … review symbol tables	| read-efficiency; Ion Text transcodable	| none	|
| [Rust Object Notation](https://github.com/ron-rs/ron)	| nope	| rust libs always have major version zero	| yes	| should be	| Can't seem to get over the fact that map's types aren't named	| RON is bad and should feel bad	|
| [EDN](https://github.com/edn-format/edn)	| Clojure, maybe?	| repo not touched in years	| yes	| 	| ¯\_(ツ)_/¯	| 	|
| [eXtensible Data Language](https://aslze.github.io/asl-doc/group___x_d_l.html)	| 	| 	| yes	| 	| ¯\_(ツ)_/¯	| 	|
| [HashiCorp Configuration Language](https://github.com/hashicorp/hcl)	| 	| 	| yes	| no: merge duplicate keys	| Human writable	| 	|
| [SAN](https://astrocorp.net/san/versions/v1.0.0/)	| 	| alpha	| yes	| "duplicate keys are strictly prohibited"	| human writable	| There's many odd prohibitations…	|
| [Protocol Buffers](https://developers.google.com/protocol-buffers/)	| decent	|	| no	| yes	| 	|	|
| [Fleece](https://github.com/couchbaselabs/fleece)	| nope	|	| no	|	| decoding speed	| "Relative byte offsets"	|
| [Protocol Json](https://github.com/dcodeIO/PSON)	| nope	|	| no	|	| small file size	|	|
| [Smalltalk Object Notation](https://github.com/svenvc/ston/)	|	|	|	|	|	|	|
| [Hierarchical_Data_Format](https://portal.hdfgroup.org/display/support/Documentation)	| 	|	|	|	|	|	|
| [ViliData](https://github.com/Sygmei/ViliData/)	| nope	| No specification	| yes	| 	| "nice and readable"	| 	|
| [WebSSON](https://pat-laugh.ca/websson-doc/)	| nope	| 	| yes	| probably	| no surprises	| the colon-means-string-equals-means-other is a surprise	|
| [Binary ERlang Term](http://bert-rpc.org/)	| github uses it	| 	| no	| 	| "eliminate type-checking and code generation"	| I like type checking and code generation...	|
| [MAML](https://maml.dev/)	| nope	| v0.1	| yes	|	| "Minimal"	| 	|
| [Network Object Transfer Arrangement](https://www.crockford.com/nota.html)	| nope	|	| no	| yes	| minimal like json, but no need to be textual	|	|
| [Word Object Transfer Arrangement](https://www.crockford.com/wota.html)	| nope	|	| no	| yes	| Nota but 64-bit	|	|

Things that are similar, but not quite similar enough

| name	| popularity	| stable?	| human-readable	| single pass readable	| goal	| why is it not actually a key-value pair format	|
| ----	| ----	| ----	| ----	| ----	| ----	| ----	|
| [ValTree](https://github.com/NatWeiss/ValTree)	| nope	| maybe?	| yes	| yes	| no braces, colons or quotes	| keys may have both a data and subkeys	|
| Registration Entries File (*.reg)	| nope	| versioned, at least	| yes	| no: merge duplicate keys	| something-windows?	| keys may have both a data and subkeys	|
| Comma Separated Values	| dominant	| kinda specified	| yes	| yes	| ???	| more of a tabular data format	|
| www-form-encoded	| http	| "living spec"	| yes	| yes	| 	| no nesting	|
| Form-Data	| http	| "living spec"	| no?	| 	| 	| no nesting; more of a container format anyway	|
| [Protocol JSON](https://github.com/dcodeIO/PSON)	| 	| 	| no	| probably	| 	| requires a schema; therefore not self-describing	|
| [Fleece](https://github.com/couchbaselabs/fleece)	| 	| 	| no	| probably	| 	| requires a schema; therefore not self-describing	|

[Rust Value](https://github.com/behnam/rust-unic) is literally rust code, I do not know why they're calling is a serialization format.

XML and [SDLlang](https://sdlang.org/) have a serialization model that includes the concept of attributes which makes it not a key-value format.

I can't tell what [Dhall](https://github.com/dhall-lang/dhall-lang)'s data model is supposed to be.

Despite protobuf's split schema, it is self-describing and is eligible. [Nimn](https://github.com/nimndata/spec) has a split schema, like protobuf, but I can't tell whether it is self-describing.
