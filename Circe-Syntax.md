The following is [circe's](https://github.com/circe/circe)'s syntax for creating a parser and builder (or, in their terminology: "decoder" and "encoder") when the implicit shapeless magic won't do.

It's definitely cleaner than what exists with this library - I wonder how much of this could be improved with Shapeless, and how much is just flat=out impossible due to JSON not being a first-class citizen of this library.


```bat
sbt
```

```sbt
set scalaVersion := "2.12.1"
set scalacOptions := Seq.empty
set libraryDependencies ++= Seq("io.circe" %% "circe-core", "io.circe" %% "circe-generic", "io.circe" %% "circe-parser").map(_ % "0.6.1")
console
```

```scala
import io.circe._, io.circe.generic.auto._, io.circe.parser._, io.circe.syntax._
case class Name(given:String, middles:Seq[String], family:String)
case class Person(n:Name, gender:String, isDead:Boolean, interests:Seq[String])
val data = Person(Name("Anon", Seq("N", "Y"), "Mouse"), "Undecided", false, Seq("Cheese", "Chess"))
data.asJson

implicit val encodePerson: Encoder[Person] = new Encoder[Person] {
  final def apply(a: Person): Json = {
    Json.fromFields(Seq(
      "name" -> a.n.asJson,
      "gender" -> a.gender.asJson,
      "isAlive" -> (! a.isDead).asJson,
      "interests" -> a.interests.asJson
    ))
  }
}
data.asJson

implicit val decodePerson: Decoder[Person] = Decoder.instance{(cur:HCursor) =>
  for (
    name <- cur.get[Name]("name").right;
    gender <- cur.get[String]("gender").right;
    isAlive <- cur.get[Boolean]("isAlive").right;
    interests <- cur.get[Seq[String]]("interests").right
  ) yield {
    Person(
      n = name,
      gender = gender,
      isDead = !isAlive,
      interests = interests
    )
  }
}
data.asJson.as[Person]
```
