1. Replace `.catchAll` with `.catch`
2. Replace `.TaggedError` with `.TaggedErrorClass`
3. Replace `.gen(this,` with `.gen({ self: this },`
4. Update usage of `Effect.Service` to use `ServiceMap.Service` with necessary polyfills and other changes to make it work in the `effect-core/logger` and `cache/core/cache-effect` files
5. Update `query-effect` to use new Pipeable prototypes

