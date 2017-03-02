Welcome to the scala-maze-solver wiki!

[This Link gives an understanding of how Scala can read in an image and process pixels internally. ](http://otfried.org/scala/image.html)

[More Reading on Buffered Image usage in Scala. ](http://otfried.org/scala/drawing.html)

[Syntax cheat sheet](http://www.newthinktank.com/2015/08/learn-scala-one-video/)

[Scala Code Examples FOR EVERYTHING](https://www.cs.helsinki.fi/u/wikla/OTS/Sisalto/examples/index.html)

## Object equality method explained:

```scala
  def canEqual(a: Any) = a.isInstanceOf[MazeNode]   
  override def equals(that: Any): Boolean = 
    that match {
      case that: MazeNode => that.canEqual(this) && this.hashCode == that.hashCode
      case _ => false
  }
```
Then "Any" class used states:
"any implementation of this method should be an equivalence relation containing the following 3 properties"
* Reflexive: x of type Any, x.equals(x) returns true
* Symmetric: x and y of type Any, x.equals(y) returns true IF AND ONLY IF y.equals(x) returns true
* Transitive: x, y, z of type AnyRef, if x.equals(y) returns true and y.equals(z) returns true, then x.equals(z) should return true

In line 4, where it says "that.canEqual(this)":
- This utilizes the canEqual() method defined just above this one to provide something similar to this in Java (this.x == that.x)

In line 5, in any scala code, typically whenever we see "_". This works similarly to how "*" in other scripting language control structures catch anything that doesn't fit the cases. In other words, "_" in the context of this line serves the same purpose as a default in a switch statement.

Maybe another way we can try to understand this block of code is as the following:
```scala
  def canEqual(a: Any) = a.isInstanceOf[MazeNode]   
  override def equals(that: Any): Boolean = 
    that match {
      case that: MazeNode => 
        that.canEqual(this) && this.hashCode == that.hashCode
      case _ => 
        false
  }
```
