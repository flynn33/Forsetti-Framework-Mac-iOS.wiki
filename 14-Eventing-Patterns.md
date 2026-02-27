## 14. Eventing Patterns

Use the event bus for low-coupling module interactions:

```swift
let token = context.eventBus.subscribe(eventType: "order.completed") { event in
    // react to event
}

context.eventBus.publish(
    event: ForsettiEvent(
        type: "order.completed",
        payload: ["orderID": "1234"],
        sourceModuleID: "com.myapp.module.orders-sync"
    )
)
```

Event naming guidance:

- use stable dot-separated names (`domain.action`).
- include minimal payload fields with explicit meaning.
- avoid schema-less event sprawl.
