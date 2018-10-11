## Compare with MobX and Redux

### Schemaless

SubX is truely schemaless while MobX and Redux are not.

MobX requires you to specify your properties and decorate them with `@observable` so it is not schemaless.

Redux "is schemaless", but most of the time you need to keep you state "flat", otherwise you will have nightmare writing reducers. So it is not truely schemaless.


### Mutability

Redux's state is immutable. For example, `state.a = 1` is not allowed. You have to `state = { ...state, a: 1 }`.
This could become cumbersome when you need to achieve `state.a.b.c.d.e = 1`:

```js
state = {
    ...state,
    a: {
        ...state.a,
        b: {
            ...state.a.b
            c: {
                ...state.a.b.c,
                d: {
                    ...state.a.b.c.d
                    e: 1
                }
            }
        }
    }
}
```

Both SubX and MobX provide mutable state, so you can just update the state like you update a normal JavaScript object.

### Predictability

This is Redux's strength. Ref: https://hackernoon.com/the-fundamental-principles-behind-mobx-7a725f71f3e8
Redux, officially, does NOT support async actions. I guess it is because predictability.


### Language coverage

Per https://www.nx-framework.com/blog/public/mobx-vs-nx/

> There are a handful important JavaScript operations that MobX can not observe. These include expando (dynamically added) properties, for in loops and sparse arrays among others. Luckily ES6 has a solution to this problem.

SubX is designed to work with JSON-style data.
It supports all the data structures that JSON supports.
It also supports tracking all kinds of operations against the data structures.

Redux's state is immutable so there is no need to observe.


### Browser support

SubX is based on Proxy which cannot be polyfilled for ES5. So SubX can only run in browsers which support Proxy.

Modern browsers all support Proxy. Microsft IE doesn't support Proxy. Microsfot Edge does support Proxy.

Redux & MobX have better browser compatibility.
