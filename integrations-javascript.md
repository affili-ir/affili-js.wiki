## Integrating with Javascript

### Out-of-the-box features:
- ✅ Conversion tracking
- ✅ Commission based on order amount
- ✅ Track affiliate coupon code conversions
- ✅ Supports lifetime commissions
- ✅ Per category commissions
- ⌛ Track order currency
- ⌛ Auto-handle recurring commissions
- ⌛ Auto-handle refunds and disputes

This guide offers an overview of the different ways your Affili code can be formatted depending on your use case and needs.

In this article, you will find the most basic base template, as well as sample templates for the following use cases:

- Cross-referencing & deduplication
- Percentage-based commissions
- Lifetime/Recurring commissions
- Track a customer (Lead/Trial tracking)

1- This is your click tracking code. Regardless of your use case, you must place this code in the head of every page of your website, between the <head> and </head> HTML tags.

```
<script src="https://script.tapfiliate.com/tapfiliate.js" type="text/javascript" async></script>
<script type="text/javascript">
  (function(t,a,p){t.TapfiliateObject=a;t[a]=t[a]||function(){ (t[a].q=t[a].q||[]).push(arguments)}})(window,'tap');
  
  tap('create', 'YOUR ACCOUNT ID', { integration: "javascript" });
  tap('detect');
</script>
```