## 1. Contract 

### 1.1. Overview

The API consists of the following central components:

* Observable
* Observer
* Subject

An *Observable* is the provider of potentially unbounded numbers of sequenced events, publishing them according to the demand received from its observers. It has the following interface:

```scala
trait Observable[+T] {
  def subscribe(observer: Observer[T]): Unit
}
```

The *Observer* is the consumer of data streamed by a producer, having the following interface:

```scala
trait Observer[-T] {
  def onNext(elem: T): Future[Ack]
  def onError(ex: Throwable): Unit
  def onComplete(): Unit
}
```

In response to a call to `observable.subscribe(observer)`, the observable starts emitting sequenced events, publishing them according to the demand signaled by subscribed observers, by means of the acknowledgement given as `Future[Ack]`. This `onNext` response is the acknowledgement that the publisher must wait for in order to decide if it can send the next event or not. `Ack` is a simple boolean value (an ADT) with the following signature:

```scala
sealed trait Ack

object Ack {
  // signals upstream that the observer is ready for onNext
  case object Continue extends Ack 
  // signals upstream that the observer is no longer interested
  // in events, triggering a subscription cancelation
  case object Cancel extends Ack
}
```

As an implementation detail, `Continue` inherits from `Future[Continue]` and `Cancel` inherits from `Future[Cancel]` - to prevent boxing in cases in which one doesn't need to create a new `Future` instance.

A `Subject` is both an `Observable` and an `Observer` at the same time and must respect the contract of both, having the following signature:

```scala
trait Subject[-I, +O] extends Observer[I] with Observable[O]
```

### 1.2. The Grammar 

In response to `Observable.subscribe(observer)` the publisher of data (the Observable) starts streaming events that MUST follow this grammar:

```
onNext* (onComplete | onError)?
```

This means that the publisher can send *zero* or more `onNext` events, followed by either an `onComplete` or an `onError`. After sending the final `onComplete` or `onError` event, the publisher MUST NOT send any more events. The final event is also marked as optional because:

1. the stream may be infinite and may never complete 
2. the observer can signal that it doesn't want to receive any more events by means of a `Future[Cancel]` response in `onNext`, after which the publisher SHOULD NOT send any more events, not even an `onComplete`

### 1.3. Observer

```scala
trait Observer[-T] {
  def onNext(elem: T): Future[Ack]
  def onError(ex: Throwable): Unit
  def onComplete(): Unit
}

sealed trait Ack // acknowledgement
object Ack {
  case object Continue extends Ack with Future[Continue]
  case object Cancel extends Ack with Future[Cancel]
}
```

#### 1.3.1. MUST signal demand by means of Continue or Cancel

When receiving `onNext` events, the Observer must return either a `Future[Continue]`, in which case it signals upstream that it wants the next `onNext`/`onComplete` event, or a `Future[Cancel]`, in which case it signals that it is no longer interested in receiving events, thus wanting to CANCEL the subscription. An Observer MUST never forget to complete the returned `Future[Ack]` with either a `Continue` or a `Cancel`, otherwise it blocks the streams.

#### 1.3.2. MAY behave either synchronously or asynchronously

Because `Continue` and `Cancel` inherit from `Future[Continue]` respectively `Future[Cancel]` directly, as an implementation detail an Observer can directly return a `Continue` or `Cancel` instance. In combination with the Observable's requirement of non-concurrent events, this is legal:

```scala
new SumObserver extends Observer[Int] {
  private var sum = 0
  
  def onNext(elem: Int): Future[Ack] = {
    sum += 0
    Continue
  }

  def onComplete(): Unit = {
    println(sum)
  }

  def onError(ex: Throwable): Unit = ex.printStackTrace()
}
```

Upstream can then choose to send the next event synchronously, or to schedule an asynchronous execution. However, an Observer SHOULD NOT perform heavy pieces of computation on the publisher's thread. Heavy pieces of computation performed on the publisher's thread can result in performance and liveness issues, preventing system-wide progress.

#### 1.3.3. MUST NOT block a publisher's thread

It is forbidden to block when the execution happens on a publisher's thread, waiting for the result of another process or for I/O. This can lead to dead-locks or in preventing the publisher to make progress in regards to other observers. Never, ever do this:

```scala
def onNext(elem: T) = {
  blocking {
    waitOnSomething()
  }
  Continue
}
```

Instead, prefer scheduling the blocking piece of computation on a thread-pool meant for I/O.

### 1.4. Observable

The `Observable` is the producer of data in this producer/consumer scheme, with the following interface:

```scala
trait Observable[+T] {
  def subscribe(observer: Observer[T]): Unit
}
```

#### 1.4.1. MUST ONLY send `onNext` events in response to demand signaled by the observer

The data-source is required to wait on the `Future[Continue]` response of the previous `onNext` event,
before sending the next `onNext` event. The following code is illegal:

```scala
for (event <- sequence) observer.onNext(event)
observer.onComplete()
```

The correct streaming of a Scala sequence to an observer would be something like this:

```scala
def stream[T](observer: Observer[T], sequence: Seq[T]): Unit = 
  executor.execute(new Runnable() {
    @tailrec
    def fastLoop(seq: Seq[T]): Unit = {
      if (seq.nonEmpty) {
        observer.onNext(seq.head) match {
          // invocation may have been synchronous, taking fast path
          case Continue => fastLoop(seq.tail)
          case Cancel => // do nothing, just stop
          case async =>
            // invocation passed an asynchronous boundary
            // reschedule streaming, after we've got our Continue response
            async.onSuccess {
              case Continue => stream(observer, seq.tail)
            }
        }
      }
      else
        observer.onComplete()
    }

    def run() = fastLoop(seq)    
  })
```

#### 1.4.2. MUST NOT call `onNext` / `onComplete` / `onError` concurrently

When calling `onNext` / `onComplete` or `onError` on an `Observable`, there needs to be a clear happens-before relationship between any 2 invocations. The following is illegal:

```scala
ec.execute(new Runnable() {
  def run() = {
    observer.onNext(1)
  }
})

observer.onComplete()
```

#### 1.4.3. SHOULD NOT wait on the `Future[Ack]` result of `onNext` for signaling `onComplete` or `onError`

Sending `onComplete` or `onError` events is not subject to the back-pressure contract of `onNext`.
This is legal:

```scala
observer.onNext(1)
observer.onComplete()
```

This too is legal:

```scala
observer.onNext(1)
observer.onError(new RuntimeException("dummy"))
```

This requirement is optional. For buffering purposes, you may want back-pressure for `onComplete` or `onError` depending on what you're doing, but as a general guideline, a data-source should not have to wait on consumers for closing a connection or for signaling an error. Note that the non-concurrent notifications rule still applies.

#### 1.4.4. MUST send onError in case of failure and cancel the subscription

In case of failure of any kind, preventing the Observable to make further progress, it MUST terminate its subscription(s) with an `onError` sent downstream, thus letting observers know that (1) the stream has ended and (2) what happened.

MUST protect calls to `onNext` / `onComplete`, sending an `onError` event downstream. What happens next is up to the Observable implementation. When a call to `onNext` / `onComplete` fails, the Observable can either:

1. send an `onError` and cancel the subscription of the guilty observer - which makes sense in case the observable is a multicast observable that sends events to multiple subscribed observers
2. send an `onError` and terminate the data source, cancel all subscriptions - if that makes sense for the Observable implementation

#### 1.4.5. MUST send onComplete in case it terminates successfully

In case of a successful termination, the publisher MUST send an onComplete event. Also, in Monifu's Rx implementation, the `onComplete` event is subject to back-pressure. Sending an `onComplete` event must follow a successful `Future[Continue]` from the previous `onNext`, in case a previous `onNext` happened, otherwise (for empty streams) an `onComplete` can be sent directly.

#### 1.4.6. Once onComplete/onError was signaled it is REQUIRED that no further events are sent

Again, the Rx grammar is this:
```
(onNext)* (onComplete | onError)?
```

An Observable MUST NOT send other events following an `onComplete` or `onError`. Immediately after signaling an `onComplete` or `onError`, the observer subscription must be considered as being *canceled*.