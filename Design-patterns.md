
# Design Patterns — Practical Guide for Node.js & Backend Engineers

This document summarizes **all design patterns discussed** during our conversation.
It is written to be **interview-ready**, **production-oriented**, and **easy to read**.

Design patterns are grouped into **three main categories**:
- Creational
- Structural
- Behavioral

Each pattern includes:
- Simple explanation
- When to use it
- Node.js-style examples
- Interview-ready takeaway

---

## 1. Design Pattern Categories

### 1️⃣ Creational Patterns
Focus on **how objects are created**.

They solve:
> “How do I create objects without tightly coupling my code to concrete classes?”

Examples:
- Builder
- Factory
- Abstract Factory
- Singleton

---

### 2️⃣ Structural Patterns
Focus on **how objects are composed or connected**.

They solve:
> “How do I structure objects so they work together cleanly?”

Examples:
- Adapter
- Decorator

---

### 3️⃣ Behavioral Patterns
Focus on **how objects behave and communicate**.

They solve:
> “How does logic flow and how do components interact?”

Examples:
- Strategy
- Observer
- Command

---

## 2. Creational Patterns

### Builder Pattern

#### What it is
Builder constructs **complex objects step by step**, especially when there are many optional fields.

#### When to use
- Many optional parameters
- Complex configuration
- Avoid large constructors

#### Example

```js
class UserBuilder {
  constructor(name, email) {
    this.user = { name, email };
  }

  setAge(age) {
    this.user.age = age;
    return this;
  }

  setRole(role) {
    this.user.role = role;
    return this;
  }

  build() {
    return this.user;
  }
}

const user = new UserBuilder("John", "john@test.com")
  .setAge(30)
  .setRole("admin")
  .build();
```

#### Interview takeaway
> Builder helps create complex objects step by step with readable and flexible construction.

---

### Abstract Factory Pattern

#### What it is
Abstract Factory creates **families of related objects** without knowing their concrete classes.

#### When to use
- Multiple related services per provider
- Switching entire systems at once
- Integrations (Shopify, Amazon, etc.)

#### Example

```js
class ShopifyFactory {
  createOrderService() {
    return new ShopifyOrderService();
  }
}

class AmazonFactory {
  createOrderService() {
    return new AmazonOrderService();
  }
}

function getFactory(provider) {
  if (provider === "shopify") return new ShopifyFactory();
  if (provider === "amazon") return new AmazonFactory();
}
```

#### Interview takeaway
> Abstract Factory creates compatible families of objects without coupling to implementations.

---

## 3. Structural Patterns

### Adapter Pattern

#### What it is
Adapter **translates one interface into another** so incompatible systems can work together.

#### When to use
- Third-party APIs
- Legacy systems
- SDK integration

#### Example

```js
class StripeAdapter {
  constructor(stripeSdk) {
    this.stripe = stripeSdk;
  }

  charge(amount) {
    return this.stripe.pay(amount);
  }
}
```

#### Interview takeaway
> Adapter allows incompatible interfaces to work together without changing existing code.

---

### Decorator Pattern

#### What it is
Decorator **adds behavior** to an object without modifying its original code.

#### When to use
- Logging
- Caching
- Retry logic
- Middleware

#### Example

```js
class LoggingDecorator {
  constructor(service) {
    this.service = service;
  }

  async getUser(id) {
    console.log("Fetching user");
    return this.service.getUser(id);
  }
}
```

#### Interview takeaway
> Decorator dynamically adds behavior while keeping the original interface intact.

---

## 4. Behavioral Patterns

### Strategy Pattern

#### What it is
Strategy allows **swapping behavior at runtime** without `if/else` logic.

#### When to use
- Multiple algorithms
- Provider-specific logic
- Runtime decisions

#### Example

```js
const strategies = {
  android: new AndroidStrategy(),
  ios: new IOSStrategy(),
};

strategies[type].process(data);
```

#### Interview takeaway
> Strategy replaces conditional logic with interchangeable behaviors.

---

### Observer Pattern

#### What it is
Observer lets **multiple listeners react** to a single event.

#### When to use
- Events
- Notifications
- Analytics
- Webhooks

#### Example

```js
eventEmitter.on("orderCreated", sendEmail);
eventEmitter.on("orderCreated", updateAnalytics);
```

#### Interview takeaway
> Observer enables loose coupling between event producers and consumers.

---

### Command Pattern

#### What it is
Command turns **an action into an object**.

#### When to use
- Jobs
- Queues
- Retries
- Undo/Redo
- Lambda handlers

#### Example

```js
class CreateOrderCommand {
  execute() {
    // create order
  }
}
```

#### Interview takeaway
> Command encapsulates actions so they can be queued, logged, or retried.

---

## 5. Important Comparisons

### Strategy vs Factory
- Factory decides **what to create**
- Strategy decides **how behavior works**

### Adapter vs Decorator
- Adapter changes interface
- Decorator adds behavior

### Command vs Observer
- Command executes actions
- Observer reacts to events

---

## 6. Final Interview Summary

> Design patterns are reusable solutions to common problems. Creational patterns manage object creation, structural patterns organize object relationships, and behavioral patterns manage interaction and logic flow. Choosing the correct pattern improves scalability, testability, and maintainability.

---

**End of documentation**
