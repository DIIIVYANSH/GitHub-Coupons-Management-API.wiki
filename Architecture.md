# Architecture Overview

The Coupons Management API follows a Strategy Pattern–based design to handle different coupon types.

---

## High-Level Flow

Controller → Service → Strategy Factory → Coupon Strategy → Repository → MySQL

---

## Components

### Controller
- Handles HTTP requests
- Accepts cart data
- Delegates processing to service layer

### Service
- Orchestrates coupon evaluation and application
- Resolves correct coupon strategy at runtime

### Strategy Factory
- Maps coupon type to corresponding strategy
- Eliminates conditional branching

### Coupon Strategies
- Each coupon type has its own implementation
- Encapsulates business rules independently

### Repository
- Handles persistence using Spring Data JPA

---

## Why Strategy Pattern?

- Open–Closed Principle compliance
- Easy addition of new coupon types
- Improved testability
- Cleaner codebase
