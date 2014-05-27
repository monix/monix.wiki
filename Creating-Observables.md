Functions for creating observables:

* [create(fn)](Creating-Observables#createfn) - creates an Observable from the specified function
* [empty](Creating-Observables#empty) - creates an Observable that doesn't emit anything besides `onComplete`
* [unit(elem)](Creating-Observables#unitelem) - creates an Observable that emits just one (given) element
* [error(ex)](Creating-Observables#errorex) - creates an empty Observable that emits the given error
* [never()](Creating-Observables#never) - creates an empty Observable that never emits anything, not even `onComplete`
* [interval(period)](Creating-Observables#intervalperiod) - creates an Observable that emits auto-incremented natural numbers (longs) spaced by a given time interval
* [continuous(elem)](Creating-Observables#continuouselem) - emits the given element repeatedly
* [range(from, until, step=1)](Creating-Observables#rangefrom-until-step1) - emits natural numbers in the given range
* [fromSequence(seq)](Creating-Observables#fromsequenceseq) - converts a Scala sequence into an Observable
* [fromIterable(iter)](Creating-Observables#fromiterableiter) - converts any kind of iterable into an Observable
* [Future[T] is viewed as an Observable[T]](Creating-Observables#futuret-is-viewed-as-an-observablet) 

See also:

* [[Subjects]]
* Scaladoc: [Observable](http://www.monifu.org/monifu/current/api/#monifu.reactive.Observable$) object
* [Intro to Rx - Simple Factory Methods](http://www.introtorx.com/Content/v1.0.10621.0/04_CreatingObservableSequences.html#SimpleFactoryMethods)

***

## create(fn)

Creates an Observable from the specified function that's meant to be executed on `subscribe()`.

<img src="https://raw.githubusercontent.com/wiki/alexandru/monifu/assets/rx-operators/create.png" />

Example of an Observable constructor for emitting `elem` a number of times equal to `nrOfTimes`:
```scala
import monifu.reactive._
import monifu.reactive.api.Ack.Continue
import monifu.concurrent.Scheduler

def emit[T](elem: T, nrOfTimes: Int)(implicit scheduler: Scheduler): Observable[T] = 
  Observable.create { observer =>
    def loop(times: Int): Unit =
      scheduler.scheduleOnce {
        if (times > 0) 
          observer.onNext(elem).onSuccess {
            case Continue => loop(times - 1)
          }
        else
          observer.onComplete()
      }
    loop(nrOfTimes)
  }

// usage sample
import monifu.concurrent.Scheduler.Implicits.global

emit(elem=30, nrOfTimes=3).dump("Emit").subscribe()
//=> 0: Emit-->30
//=> 1: Emit-->30
//=> 2: Emit-->30
//=> 3: Emit completed
```

## empty()

Creates an observable that doesn't emit anything, but immediately calls `onComplete` instead.

<img src="https://raw.githubusercontent.com/wiki/alexandru/monifu/assets/rx-operators/empty.png" />

Example:
```scala
val obs = Observable.empty[Int]

obs.dump("Sample").subscribe()
//=> 0: Sample completed
```

## unit(elem)

Creates an observable that doesn't emit anything, but immediately calls `onComplete` instead.

<img src="https://raw.githubusercontent.com/wiki/alexandru/monifu/assets/rx-operators/unit.png" />

Example:
```scala
val obs = Observable.unit("Hello, world!")

obs.dump("Sample").subscribe()
//=> 0: Sample-->Hello, world!
//=> 1: Sample completed
```

## error(ex)

Creates an empty Observable that emits the given error.

<img src="https://raw.githubusercontent.com/wiki/alexandru/monifu/assets/rx-operators/error.png" />

```scala
val obs = Observable.error(new RuntimeException("Dummy"))

obs.dump("Sample").subscribe()
//=> 0: Sample-->java.lang.RuntimeException: Dummy
```

## never()

Creates an empty `Observable` that never emits anything, not even `onComplete`. Useful for debugging purposes.

<img src="https://raw.githubusercontent.com/wiki/alexandru/monifu/assets/rx-operators/never.png" />

## interval(period)

Creates an Observable that emits auto-incremented natural numbers (longs) spaced by a given time interval. Starts from 0 with no delay, after which it emits incremented numbers spaced by the `period` of time.

<img src="https://raw.githubusercontent.com/wiki/alexandru/monifu/assets/rx-operators/interval.png" />

```scala
import concurrent.duration._

Observable.interval(1.second).take(3).dump("Sample").subscribe()
//=> 0: Sample-->0
//=> 1: Sample-->1
//=> 2: Sample-->2
//=> 3: Sample completed
```

## continuous(elem)

Creates an Observable that continuously emits the given ''item'' repeatedly.

```scala
import concurrent.duration._

Observable.continuous("Abc").take(3).dump("Sample").subscribe()
//=> 0: Sample-->Abc
//=> 1: Sample-->Abc
//=> 2: Sample-->Abc
//=> 3: Sample completed
```

## range(from, until, step=1)

Creates an Observable that emits natural numbers in the *[from;until)* interval with non-zero step value `step` (the increment, default is 1).

<img src="https://raw.githubusercontent.com/wiki/alexandru/monifu/assets/rx-operators/range.png" />

```scala
Observable.range(1, 10, step=2).dump("Sample").subscribe()
//=> 0: Sample-->1
//=> 1: Sample-->3
//=> 2: Sample-->5
//=> 3: Sample-->7
//=> 4: Sample-->9
//=> 5: Sample completed
```

## fromSequence(seq)

Converts a Scala sequence ([Seq[T]](http://www.scala-lang.org/api/current/index.html#scala.collection.Seq)) into  an Observable.

<img src="https://raw.githubusercontent.com/wiki/alexandru/monifu/assets/rx-operators/fromSequence.png" />

```scala
Observable.fromSequence(List("A", "B", "C")).dump("Sample").subscribe()
//=> 0: Sample-->A
//=> 1: Sample-->B
//=> 2: Sample-->C
//=> 3: Sample completed
```

## fromIterable(iter)

Converts any kind of `Iterable` (either Java's [Iterable](http://docs.oracle.com/javase/7/docs/api/java/lang/Iterable.html) or Scala's [Iterable](http://www.scala-lang.org/api/current/index.html#scala.collection.Iterable)) into an Observable.

<img src="https://raw.githubusercontent.com/wiki/alexandru/monifu/assets/rx-operators/fromIterable.png" />

```scala
Observable.fromIterable(List("A", "B", "C")).dump("Sample").subscribe()
//=> 0: Sample-->A
//=> 1: Sample-->B
//=> 2: Sample-->C
//=> 3: Sample completed
```

## Future[T] is viewed as an Observable[T]

Monifu defines the following implicit conversions visible whenever you have a Scala [Future[T]](http://docs.scala-lang.org/overviews/core/futures.html) and want an `Observable[T]`:

```scala
  implicit def FutureIsObservable[T](future: Future[T])(implicit scheduler: Scheduler): Observable[T] =
    Observable.create { o =>
      val observer = SafeObserver(o)

      future.onComplete {
        case Success(value) =>
          observer.onNext(value).onSuccess {
            case Continue =>
              observer.onComplete()
          }
        case Failure(ex) =>
          observer.onError(ex)
      }
    }
```

This means that you can for example `flatMap` over futures:

```scala
observable.flatMap(x => WS.request(s"http://some.endpoint.com/fetch?token=$x").get)
```