# BXGY Coupon – Detailed Logic

BXGY is the most complex coupon type implemented in the system.

---

## Coupon Definition Example

```json
{
  "buyProducts": [{ "productId": 1, "quantity": 2 }],
  "getProducts": [{ "productId": 3, "quantity": 1 }],
  "repetitionLimit": 2
}

## Step-by-Step Evaluation

* Calculate total quantity of buy products in cart
* Determine maximum repetitions:
* min(totalBuyQty / requiredBuyQty, repetitionLimit)
* Calculate total free items allowed
* Select cheapest eligible free items
* Apply discount equal to free items’ price

## Key Design Decisions

* Free items are applied as discounts, not quantity increments

* Prevents over-discounting

* Ensures financial correctness