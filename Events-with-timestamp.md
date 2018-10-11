## Events with timestamp

Want events with timestamp? RxJS provides us with [such an operator](https://rxjs-dev.firebaseapp.com/api/operators/timestamp).

```js
import { timestamp } from 'rxjs/operators'

const rectangle = SubX.create({ position: { } })
rectangle.$.pipe(timestamp()).subscribe(console.log)
rectangle.position.x = 0
```

#### Console output

```
Timestamp {
    value:
    { type: 'SET',
        val: 0,
        oldVal: undefined,
        path: [ 'position', 'x' ] },
    timestamp: 1537247605018 }
```


### flat event with timestamp

Want a flat event with timestamp instead? While, you can [map](https://rxjs-dev.firebaseapp.com/api/operators/map) it.

```js
import { timestamp, map } from 'rxjs/operators'

const rectangle = SubX.create({ position: { } })
rectangle.$.pipe(
    timestamp(),
    map(event => ({ ...event.value, timestamp: event.timestamp }))
).subscribe(console.log)
rectangle.position.x = 0
```

#### Console output

```
{ type: 'SET',
    val: 0,
    oldVal: undefined,
    path: [ 'position', 'x' ],
    timestamp: 1537248003912 }
```