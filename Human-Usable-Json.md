Formats that are trying to be a more human-friendly json. This is a survey of features added to those languages

All formats listed here

* are human-readable
* are a strict superset of json (i.e. a parser for this format will read a valid json file)
* have no logical primitives outside those allowed by json (except possibly NaN and Inf)

| name	| Implicit root object 	| comments	| '=' as separator	| newline-delimited values	| trailing comma	| single-quoted strings	| unquoted strings	| multiline strings	| key paths	| units format	| more booleans	| lenient numbers	| misc stupid-complex things	|
| ----	| ----	| ----	| ----	| ----	| ----	| ----	| ----	| ----	| -----	| ----	| ----	| ---	| ---	|
| [cson](https://github.com/lifthrasiir/cson)	| yes	| \# line	| yes	| yes	| yes	| yes	| yes	| "verbaitim"	| no	| no	| none	| no	| no	|
| [ucl](https://github.com/vstakhov/libucl)	| yes	| \# line; /* block	| yes	|	| yes	| no	| yes	| here document	| yes	| time (to seconds) / metric / binary	| "yes", "no", "on", "off"	| hex	| merge duplicate keys, macros including 'include', variables	|
| [HOCON](https://github.com/typesafehub/config/blob/master/HOCON.md)	| yes	| \# or // line	| yes	| yes	| yes	| no	| yes	| triple-quoted	| yes	| time (to milliseconds) / metric / binary	| "yes", "no", "on", "off"	| no	| self-references; includes	|
| [Hjson](https://hjson.org/)	| deprecated	| \# or // line; /* block	| no	| yes	| yes	| no	| yes	| triple-apostrophied	| no	| no	| none	| experimental (hex; NaN & Inf)	| no	|
| [json5](http://json5.org/)	| no	| // line; /* block	| no	| no	| yes	| yes	| keys only	| escape newline	| no	| no	| none	| hex; NaN & Inf; leading or trailing '.'; leading '+'	| no	|
| [lcon](https://github.com/ar-nelson/lcon)	| yes	| \# line; \#: block	| no	| yes	| no	| no	| yes	| "yaml-style"	| yes	| no	| none	| no	| inferred everything; whitespace significance	|
| [rson](http://web.archive.org/web/20160604130020/https://code.google.com/p/rson/wiki/Manual)	| yes	| \# line	| yes	| yes	| no?	| no	| yes	| triple-quoted; '=' delimitered	| yes	| no	| none	| hex; binary; octal; leading '0's; ignored '_'	| whitespace significance	|
| [hcl](https://github.com/hashicorp/hcl)	| yes	| \# or // line; /* block	| yes	| 	| 	| no	| no	| here document	| yes	| 	| none	| hex; octal	| merge duplicate keys	|
| [jsonc](https://komkom.github.io/)	| yes	| // line; /* block	| no	| no	| unspecified	| no	| yes	| no	| no	| no	| none	| no	| no	|

* metric units refers to kilo, mega, giga, etc. 1kilo == 1000
* binary units refers to kibi, mebi, gibi, etc. 1kibi == 1024
* time units refers to day, minute, second, etc. The multiplier may differ; for time (to seconds) 1 minute == 60, but for time (to milliseconds) 1 minute == 60000.
* Strangely, nothing supports mili, micro, etc. The sub-unit metric units. Maybe because they all talk in terms of bytes and millibyte doesn't make sense.
