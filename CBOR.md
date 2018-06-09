## Tags

http://www.iana.org/assignments/cbor-tags/cbor-tags.xhtml

### Convert to a data type not in the ADT

Supporting these tags would require extending the CborValue ADT.

Enough other formats have explicit DateTime support that supporting that is probably a good idea. The same can't be said for the others, even if they are general purpose.

* General Purpose
  * 0/1 (String/Epoch-serialized Datetime)
  * 32 (URI)
  * 35 (Regular Expression)
  * 37 (UUID)
  * 103 (Geographic Coordinates)
  * 260/261 (IP Address / IP Address with mask)
  * 1001 (Extra-precision time)
  * 1002 (Time Duration) (Not defined as of 2018-06-09)
  * 1003 (Time Period) (Not defined as of 2018-06-09)
  * 22098 (pointers?)
* Not general purpose
  * 36/257 (MIME message)
  * 60 (Web Token)
  * 120 (date/time and location tuple)
  * 15309736 (RAINS Message)

### Convert to a data type already in the ADT

These can be supported without changing any part of the interface. This is probably the easiest category to support.

* More numbers
  * 2/3 (Big Integer)
  * 4/5/264/265 (Big Floats)
  * 30 (Rational)
* 24 (delayed parse) (by ignoring the "delayed" part) (???)
* 33/34 (semantically bytestr; serialized as UTF-8 string)
* 262 (embedded json) (semantically a map/array; serialized as byte (why not UTF-8?) string)
* 55799 (self-describe; identity function)

### Annotations

Not sure whether its worth being able to present this. Like, for tag 38, changing `CborValueString(value:String)` to `CborValueString(value:String, lang:Option[String])` is possible, but why?

* 21/22/23 (expected bytestr encoding in JSON)
* 38 (language-tagged string)
* 39 (object-identifier semantics)
* 16/17/18/96/97/98 (signing and encryption)
* 258 (set) (my thing doesn't discriminate between arrays and maps; it almost certainly wouldn't care that a thing is a set)

### Affects parsing

Things that don't affect the interface, but would require heavy changes to the parser internals

* 25/256 (string interning)
* 26/27 (object with type name and constructor parameter list)
  * Possibly similar to YAML's "this object is an java.awt.Point" annotations, which I have no intention of supporting
* 28/29 (shared reference; recursion)
* 16/17/18/96/97/98 (signing and encryption)

### ????

I do not understand this document

* 263 https://github.com/toravir/CBOR-Tag-Specs/blob/master/hexString.md
  From the name, I'd guess "semantically a bytestr; serialized as a hex-encoded UTF-8 string", but
  the actual specification is more a sequence of words than a sentence.
