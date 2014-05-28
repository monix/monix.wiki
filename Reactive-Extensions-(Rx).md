Monifu has a Reactive Extensions (Rx) implementation, inspired by [Rx.NET](https://rx.codeplex.com/), [RxJava](https://github.com/Netflix/RxJava) and [Reactive Streams](http://www.reactive-streams.org/).

Compared with the classic Rx implementation, Monifu does back-pressure for both safety and correctness.

## Introduction

Lets take the classic [Iterator](http://www.scala-lang.org/api/current/index.html#scala.collection.Iterator) interface:
```scala
trait Iterator[+A] {
  def hasNext: Boolean
  def next: A
}
```

This interface allows a [Consumer](https://en.wikipedia.org/wiki/Producer%E2%80%93consumer_problem) to consume items emitted by a Producer by continuously asking for the same element. Actually in Scala we can collapse this interface to a single function signature, for didactical purposes:

```scala
() => Try[Option[A]]
```

The downside of this approach is that the call for producing the next element is synchronous and thus [blocking](https://en.wikipedia.org/wiki/Blocking_(computing)). It would be nice if the Producer would emit events to consumers when those items are available. Thus, we can invert the function signature above into:

```scala
Try[Option[A]] => ()
```

And if we are to describe the above function with an interface, we'd get:

```scala
trait Observer[-A] {
  def onNext(elem: A): Unit
  def onComplete(): Unit
  def onError(ex: Throwable): Unit
}
```

This is exactly the interface exposed by the [classic Rx implementation](https://rx.codeplex.com/). The idea being that you give an `Observer` instance to a *producer* and that producer can then push items in it. Note that in comparison with `Iterator[+A]`, which is covariant, this interface is [contra-variant](https://en.wikipedia.org/wiki/Covariance_and_contravariance_(computer_science)).

Well actually Monifu's implementation does back-pressure for safety and correctness, so the above interface looks like this:

```scala
trait Observer[-T] {
  def onNext(elem: T): Future[Ack]
  def onComplete(): Unit
  def onError(ex: Throwable): Unit
}

sealed trait Ack
object Ack {
  case object Continue extends Ack
  case object Done extends Ack
}
```

The idea being that when a producer calls `Observer.onNext` it receives either a `Continue` or a `Done` as a [Future](http://docs.scala-lang.org/overviews/core/futures.html), signaling either when it can send the next element, or if the observer is no longer interested in receiving data.

Now lets take the classic [Iterable](http://www.scala-lang.org/api/current/index.html#scala.collection.Iterable) interface:
```scala
trait Iterable[+A] {
  def iterator(): Iterator[A]
}
```

An `Iterable` is a factory of iterators. Collections need to implement it because otherwise `Iterators` themselves are mutable and are only traversable once - as in, if you need to traverse the same collection a second time or with a different consumer, you'll need a new iterator instance. Lets flip that as well:

```scala
trait Observable[+A] {
  def subscribe(observer: Observer[A]): Unit
}
```

An `Observable` is thus like an `Iterable`, a factory for building producers of data that are pushing data into consumers, called `Observers`. When you've got an `Observable` and you want an `Observer` to listen to it, you subscribe to that Observable by means of the `subscribe(observer)` function.

## Example

Lets say we want to do HTTP requests every second, polling a server for fresh data, by means of Play Framework's [HTTP client](http://www.playframework.com/documentation/2.2.3/ScalaWS) (just an example, anything producing Futures works):

```scala
import monifu.concurrent.Scheduler.Implicits.global
import play.api.libs.ws._
import monifu.reactive._

// emits an auto-incremented number, every second
Observable.interval(1.second)
  // drops the first 10 emitted events
  .drop(10) 
  // takes the first 100 emitted events  
  .take(100) 
  // per second, makes requests and concatenates the results
  .flatMap(x => WS.request(s"http://some.endpoint.com/request?tick=$x").get())
  // filters only valid responses
  .filter(response => response.status == 200) 
  // processes response, selecting the body
  .map(response => response.body) 
  // creates subscription, foreach response printing it
  .foreach(x => println(x)) 
```

## Further Reading

* [[Creating Observables]]
* [[Subjects]]