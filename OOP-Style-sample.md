## OOP-Style sample

If you are a big fan of OOP, here is another sample for you:

```js
const Person = new SubX({ firstName: '' })

const person1 = new Person()
person1.$.subscribe(console.log)
person1.firstName = 'Tyler'

const person2 = new Person({ firstName: 'Peter' })
person2.$.subscribe(console.log)
person2.firstName = 'David'
```

So you can create a `Person` class first, then create as many persons (such as `person1` & `person2`) as you want using this class.

#### Console output

```
{ type: 'SET', path: ['firstName'], val: 'Tyler', oldVal: '' }
{ type: 'SET', path: ['firstName'], val: 'David', oldVal: 'Peter' }
```