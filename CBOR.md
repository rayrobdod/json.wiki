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
  * 22098 (pointers?)
* Not general purpose
  * 36/257 (MIME message)
  * 15309736 (RAINS Message)

### Convert to a data type already in the ADT

These can be supported without changing any part of the interface. This is probably the easiest category to support.

* More numbers
  * 2/3 (Big Integer)
  * 4/5/264/265 (Big Floats)
  * 30 (Rational)
* 24 (delayed parse) (by ignoring the "delayed" part) (???)
* 33/34 (semantically bytestr; serialized as UTF-8 string)
* 55799 (self-describe; identity function)

### Annotations

Not sure whether its worth being able to present this. Like, for tag 38, changing `CborValueString(value:String)` to `CborValueString(value:String, lang:Option[String])` is possible, but why?

* 21/22/23 (expected bytestr encoding in JSON)
* 38 (language-tagged string)
* 39 (object-identifier semantics)

### Affects parsing

Things that don't affect the interface, but would require heavy changes to the parser internals

* 25/256 (string interning)
* 26/27 (object with type name and constructor parameter list)
  * Possibly similar to YAML's "this object is an java.awt.Point" annotations, which I have no intention of supporting
* 28/29 (shared reference; recursion)
