# Pricing
```
{
  id: number;
  type: 'VENDOR_SUBSCRIPTION' | 'VENDOR_ADDITIONAL' | 'CUSTOMER_SUBSCRIPTION'
  alias: 'Subleaser Access Subscription' | 'Add More Properties' | 'View Contact Subscription'
  pricePerItem: number;
  canHaveMultiple: boolean;
}
```
# PropertySummary
```
{
  id: number;
  title: string;
  startDate: timestamp (YYYY-MM-DDT00:00:00);
  duration: number;
  thumbnail: string (uri);
  pricePerMonth: number;
}
```