Functions for creating observables:

* [create](Creating-Observables#create) - creates an Observable from the specified function
* [empty](Creating-Observables#empty) - creates an Observable that doesn't emit anything besides `onComplete`

***

## create()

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

obs.subscribe(_ => (), ex => (), () => println("COMPLETED"))
// => COMPLETED
```