# Debugging Notes – Shop Billing

## Bug 1: Null Coupon Exception
- **Location:** `GetDiscount()` method
- **Cause:** Calling `ToUpper()` when the coupon value is null caused a NullReferenceException.
- **Fix:** Added a null check before calling `ToUpper()`.

## Bug 2: Incorrect Subtotal
- **Location:** `GetSubtotal()` method
- **Cause:** The loop started at index 1, skipping the first cart item.
- **Fix:** Changed the starting index from 1 to 0.

## Bug 3: Coupon Minimum Amount
- **Location:** `GetDiscount()` method
- **Cause:** The condition used `subtotal > 1000`, so a subtotal of exactly 1000 was rejected.
- **Fix:** Changed the condition to `subtotal >= 1000`.

## Bug 4: Incorrect Discount Calculation
- **Location:** `GetDiscount()` method
- **Cause:** Integer division in `10 / 100` returned 0.
- **Fix:** Changed the calculation to `subtotal * 0.10m`.

## Bug 5: Incorrect GST Calculation
- **Location:** `GetTotal()` method
- **Cause:** GST was calculated on the original subtotal instead of the discounted amount.
- **Fix:** Changed the calculation to `(subtotal - discount) * 0.18m`.

## Copilot Verification
GitHub Copilot was used to understand the first exception and identify its possible cause. The suggested explanation was checked using the debugger and the program was tested after applying the fix.