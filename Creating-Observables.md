Functions for creating observables:

* [create(fn)](Creating-Observables#createfn) - creates an Observable from the specified function
* [empty](Creating-Observables#empty) - creates an Observable that doesn't emit anything besides `onComplete`
* [unit(elem)](Creating-Observables#unitelem) - creates an Observable that emits just one (given) element
* [error(ex)](Creating-Observables#errorex) - creates an empty Observable that emits the given error
* [never()](Creating-Observables#never) - creates an empty Observable that never emits anything, not even `onComplete`

See also:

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

