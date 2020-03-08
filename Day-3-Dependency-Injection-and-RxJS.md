## Day 03 - Services, Dependency Injection and RxJS
### Projects:
|     |     |
| --- | --- |
| [fun-with-di](https://github.com/kobi2294/Course-032020-HCL-Angular/tree/master/Day%2003/fun-with-di) | Angular Dependency Injection | 
| [fun-with-rxjs](https://github.com/kobi2294/Course-032020-HCL-Angular/tree/master/Day%2003/fun-with-rxjs) | Intro to RxJS subjects and stateful services |
| [reactive-colors](https://github.com/kobi2294/Course-032020-HCL-Angular/tree/master/Day%2003/reactive-colors) | RxJS operators through colors search engine sameple |

### Introduction to Dependency Injection 
* We talked about the motivation to use a dependency injection infrastructure
* We saw how to create a service - an object encapsulating a bit of logic and perhaps data
* We defined the terms:
    * **Injection request** - A consumer that asks for a dependency (service) in the constructor
    * **Injector** - An object responsible for resolving (providing, injecting) the injection request
    * **Provider** - The algorithm, or logic, used to resolve the injected object
* We saw how to define injecter and provider using the `providers` property of a Module, or Component
* We understood the effect of defining a component as injector, and how to use the component hierarchy as injector hierarchy
* We saw that we can not use an interface as injection request and used an abstract class instead
* We saw how to define a provider that used another class instead of the requested class
* Finally, we saw how to define a service as Injectable so it can also consume dependencies

### Introduction to RxJS
* We understood the meaning of a `Stream`
* We defined what an `Observer<T>` is and understood that it has 3 methods
    * `next(T)`
    * `complete()`
    * `error(err)`
* We understood that `Observable<T>` is an object that allows observers to subscribe
    * `subscribe(Observer<T>)`
* We saw how to define an observer explicitly by supplying the 3 methods and their implementation
* We saw how to create an observable using the `interval` operator
* We saw that 2 observers that subscribe on different times, get different sets of events that are not synchronized
* We understoof the difference between **cold** observables and **warm** observables
* We saw how to create a custom observable using the observable constructor
* We got familiar with the `Subject` object and understood that it is basically an event...
* We learned about `BehaviorSubject` and understood that it is just a subject that sends the latest event to a new observer on the moment of subscription
* We learned how to develop stateful services using `BehaviorSubject` and expose it as an observable using the `.asObservable()` method
* We understood that if we subscribe to an observable we must also unsubscribe from it when we are done with it to avoid memory leaks
* We saw that we can bind directly to an observable using the `async pipe` in the html

### Introduction to `RxJS` operators
* We talked about the concept of operators in math, strings and arrays
* We understood that RxJS operators create observables. 
* We saw 3 documentation web sites that serve as reference guide for reactive operators
    * [ReactiveX docs](http://reactivex.io/)
    * [RxJS docs](https://rxjs-dev.firebaseapp.com/)
    * [Rx Marbles](https://rxmarbles.com/)
* We covered some simple operators
    * [map](https://rxjs-dev.firebaseapp.com/api/operators/map)
    * [from](https://rxjs-dev.firebaseapp.com/api/index/function/from)
    * [interval](https://rxjs-dev.firebaseapp.com/api/index/function/interval)
    * [filter](https://rxjs-dev.firebaseapp.com/api/operators/filter)
    * [take](https://rxjs-dev.firebaseapp.com/api/operators/take)
    * [takeLast](https://rxjs-dev.firebaseapp.com/api/operators/takeLast)
    * [skip](https://rxjs-dev.firebaseapp.com/api/operators/skip)
    * [skipLast](https://rxjs-dev.firebaseapp.com/api/operators/skipLast)
    * [merge](https://rxjs-dev.firebaseapp.com/api/index/function/merge)
* We created an example that uses observable to convert user search keyword into a list of matching results (Colors)
* We Understood that the `map` operator cannot be used when we apply an asyncronous function on each event because it creates an Observable of Promises
* We saw how to use `mergeMap` and `SwitchMap` as asynchronous alternative for map when using async projections
* We understood the difference between [mergeMap](https://rxjs-dev.firebaseapp.com/api/operators/mergeMap) and [switchMap](https://rxjs-dev.firebaseapp.com/api/operators/switchMap)




