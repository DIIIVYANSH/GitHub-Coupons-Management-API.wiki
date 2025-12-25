##API Reference

**Page name:** `API Reference`

```md
# API Reference

---

## Create Coupon

POST `/coupons`

Creates a new coupon.

---

## Get All Coupons

GET `/coupons`

Returns all coupons stored in the system.

---

## Preview Applicable Coupons

POST `/applicable-coupons`

- Returns all applicable coupons for a given cart
- Does not mutate the cart

---

## Apply Coupon

POST `/apply-coupon/{id}`

- Applies a single coupon
- Returns updated cart with discounts