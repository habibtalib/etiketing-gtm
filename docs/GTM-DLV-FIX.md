# GTM Data Layer Variable Configuration Fix

## Issue Identified
The GTM Data Layer Variables are configured to read `transaction_details.*` but the website implementation pushes data as `booking_details.*`.

## Required Changes in GTM Console

### Update All Data Layer Variables

Navigate to **Variables** → **User-Defined Variables** and update each Data Layer Variable:

| Variable Name | Current Value (Wrong) | Change To (Correct) |
|--------------|----------------------|-------------------|
| DLV - Transaction ID | `transaction_details.booking_no` | `booking_details.booking_no` |
| DLV - Total Amount | `transaction_details.total_amount` | `booking_details.total_amount` |
| DLV - Customer Email | `transaction_details.customer_email` | `booking_details.customer_email` |
| DLV - Route From | `transaction_details.route_from` | `booking_details.route_from` |
| DLV - Route To | `transaction_details.route_to` | `booking_details.route_to` |
| DLV - Operator | `transaction_details.operator` | `booking_details.operator` |
| DLV - Currency | `transaction_details.currency` | `booking_details.currency` |

## Step-by-Step Fix

For each Data Layer Variable:

1. **Click** on the variable name in the Variables list
2. **Edit** the configuration
3. **Update** the **Data Layer Variable Name** field:
   - Remove: `transaction_details.`
   - Replace with: `booking_details.`
4. **Save** the variable

## Why This Fix is Needed

The website code pushes data in this format:
```javascript
dataLayer.push({
    'event': 'booking_step',
    'booking_details': {  // ← Note: booking_details, not transaction_details
        'booking_no': 'ETK123456',
        'total_amount': 150.00,
        'route_from': 'Kuala Lumpur',
        'route_to': 'Singapore',
        // ... other fields
    }
});
```

GTM must use the exact same property names to read this data.

## Testing After Fix

1. **Save** all variable changes
2. **Submit** the GTM container with version notes: "Fixed DLV names from transaction_details to booking_details"
3. **Preview** the container
4. Navigate through the booking flow
5. In GTM Preview, check **Variables** tab to verify values are being captured

## Expected Result

After this fix, you should see:
- ✅ Variables populated with actual values (not "undefined")
- ✅ Tags firing with correct data
- ✅ Events appearing in GA4 Real-Time reports with proper parameters
- ✅ E-commerce data flowing to GA4 reports

## Alternative Option

If you prefer to keep `transaction_details` in GTM (for consistency with other implementations), you would need to update the website code instead. However, since `booking_details` is already implemented and working, it's easier to update GTM to match.