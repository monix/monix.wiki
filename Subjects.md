A `Subject` is both an `Observer[I]` and an `Observable[O]` at the same time. A `Subject` instance can thus act like a bridge, or a proxy producers and consumers. Because it is an `Observer` it can subscribe to `Observables` and because it is an `Observable` it can be subscribed to. Its definition is in fact:

```scala
trait Subject[-I, +O] extends Observable[O] with Observer[I]
```

Or to put it another way, if an `Observable[T]` is the equivalent of a [Future[T]](http://docs.scala-lang.org/overviews/core/futures.html), then a `Subject[T,T]` is the equivalent of a [Promise[T]](http://docs.scala-lang.org/overviews/core/futures.html) ... i.e. a way to build or connect Observables.

Most commonly, a `Subject` instance is used to transform a unicast (cold) `Observable` into a multicast (hot) one, by means of:

```scala
val connectableObservable = 
  observable.multicast(subjectInstance)

// make subscriptions
connectableObservable.subscribe()
connectableObservable.subscribe()

// connect, starting the stream and sharing 
// the same source between all observers
val connection = connectableObservable.connect()

// ...
// later you can stop the stream, sending `onComplete` to all subscribers
connection.cancel()
```

The following `Subject` types are available:

* [PublishSubject](Subjects#publishsubject)
* [BehaviorSubject](Subjects#behaviorsubject)
* [ReplaySubject](Subjects#replaysubject)
* [AsyncSubject](Subjects#asyncsubject)

## PublishSubject

A `PublishSubject` emits to a subscriber only those items that are
emitted by the source subsequent to the time of the subscription.

<img src="https://raw.githubusercontent.com/wiki/alexandru/monifu/assets/rx-operators/S.PublishSubject.png" />

If the source terminates with an error, the `PublishSubject` will not emit any
items to subsequent subscribers, but will simply pass along the error
notification from the source Observable.

<img src="https://raw.githubusercontent.com/wiki/alexandru/monifu/assets/rx-operators/S.PublishSubject.e.png" />

Working with a simple subject:
```scala
import monifu.reactive.subjects.PublishSubject

val subject = PublishSubject[Int]()
subject.dump("Subject").subscribe()

subject.onNext(1)
//=> 0: Subject-->1

subject.onComplete()
//=> 1: Subject completed
```

**WARNING:** Subjects obey the Monifu Rx contract, meaning that `onNext` call events must respect the back-pressure mechanism (i.e. `onNext` returns a `Future[Ack]` and must not be called until the previous `onNext` is done) and must not be concurrent. For example, in the above snippet a second call to `onNext` immediately after the first one would have been illegal (without checking the result of the first call).

Transforming a cold observable into a multicast observable backed by a `PublishSubject` is easy:
```scala
import concurrent.duration._
import monifu.reactive.Observable
import monifu.reactive.subjects.PublishSubject
import monifu.concurrent.Scheduler.Implicits.global

val obs = Observable.interval(1.second).multicast(PublishSubject[Int]())
// creating subscriptions
obs.dump("Sub1").subscribe()
// starting the stream
val cancelable = obs.connect()

// ...
// can later be canceled, completing all observers in the process
cancelable.cancel()
```

Actually, the `Observable` interface has a shortcut `multicast(publishSubject)`, which is the `publish()` method:
```scala
Observable.interval(1.second).publish()
```

## BehaviorSubject

`BehaviorSubject` when subscribed, will emit the most recently emitted item by the source,
or the `initialValue` (as the seed) in case no value has yet been emitted, the continuing
to emit events subsequent to the time of invocation.

<img src="https://raw.githubusercontent.com/wiki/alexandru/monifu/assets/rx-operators/S.BehaviorSubject.png" />

When the source terminates in error, the `BehaviorSubject` will not emit any items to
subsequent subscribers, but instead it will pass along the error notification.

<img src="https://raw.githubusercontent.com/wiki/alexandru/monifu/assets/rx-operators/S.BehaviorSubject.png" />

Example
```scala
import monifu.reactive.subjects.BehaviorSubject
val subject = BehaviorSubject[Int](0)

subject.dump("Behavior").subscribe()
//=> 0: Behavior-->0

subject.onNext(1)
//=> 0: Behavior-->1

subject.onComplete()
//=> 1: Behavior completed
```

The `Observable` interface has a handy shortcut for creating a multicast connectable observable, backed by a `BehaviorSubject`:

```scala
val obs = Observable.interval(1.second).behavior()

// creating subscriptions
obs.dump("Sub1").subscribe()

// starting the stream
val cancelable = obs.connect()

// ...
// can later be canceled, completing all observers in the process
cancelable.cancel()
```

## ReplaySubject

`ReplaySubject` emits to any observer all of the items that were emitted
by the source, regardless of when the observer subscribes.

<img src="https://raw.githubusercontent.com/wiki/alexandru/monifu/assets/rx-operators/S.ReplaySubject.png" />

**NOTE:** the default implementation for `ReplaySubject` is based on an unbounded buffer. Must be used with care, since with infinite streams comes infinite memory requirements ;-)

The `Observable` interface has a handy shortcut for creating a multicast connectable observable, backed by a `ReplaySubject`:

```scala
val obs = Observable.interval(1.second).replay()

// creating subscriptions
obs.dump("Sub1").subscribe()

// starting the stream
val cancelable = obs.connect()

// ...
// can later be canceled, completing all observers in the process
cancelable.cancel()
```

## AsyncSubject

An `AsyncSubject` caches and only emits the last value received by `onNext` after it has been completed with `onComplete`. If `onNext` never happens, then it doesn't emit anything. Observers subscribed after completion also receive the last emitted value.

<img src="https://raw.githubusercontent.com/wiki/alexandru/monifu/assets/rx-operators/S.AsyncSubject.png" />

Example:
```scala
import monifu.concurrent.Scheduler.Implicits.global
import monifu.reactive.subjects.AsyncSubject

val subject = AsyncSubject[Int]()
subject.dump("Sub1").subscribe()

subject.onNext(1) 
subject.onNext(2)
subject.onComplete()
//=> 0: Sub1-->2
//=> 1: Sub1 completed

// subscribing after completion
subject.dump("Sub2").subscribe()
//=> 0: Sub2-->2
//=> 1: Sub2 completed
```

However, if `onError` happens, then `AsyncSubject` only emits the error and nothing else.

<img src="https://raw.githubusercontent.com/wiki/alexandru/monifu/assets/rx-operators/S.AsyncSubject.e.png" />

```scala
import monifu.concurrent.Scheduler.Implicits.global
import monifu.reactive.subjects.AsyncSubject

val subject = AsyncSubject[Int]()
subject.dump("Sub1").subscribe()

subject.onNext(1)
subject.onNext(2)
subject.onError(new RuntimeException("dummy"))
0: Sub1-->java.lang.RuntimeException: dummy

// subscribing after completion
subject.dump("Sub2").subscribe()
0: Sub2-->java.lang.RuntimeException: dummy
```
