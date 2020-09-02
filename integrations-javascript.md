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

**This guide offers an overview of the different ways your Affili code can be formatted depending on your use case and needs.**


**1-** This is your click tracking code. Regardless of your use case, you must place this code in the head of every page of your website, between the `<head>` and `</head>` HTML tags.

```javascript
<script src="https://analytics.affili.ir/scripts/affili-js.js" type="text/javascript" async></script>
<script type="text/javascript">
  window.affiliData = window.affiliData || [];function affili(){affiliData.push(arguments);}
  
  affili('create', 'YOUR ACCOUNT ID');
  affili('detect');
</script>
```
Make sure to replace `YOUR ACCOUNT ID` with your actual account id.


**2-** Whenever a conversion takes place, you will need to signal our platform that this happened. To do so, you can use our conversion page code. This code is usually placed on your thank you page, right after the order has been completed, or the lead data has been collected. There are several levels of integration possible with this code. By far the easiest is by using the following snippet:


```javascript
<script src="https://analytics.affili.ir/scripts/affili-js.js" type="text/javascript" async></script>
<script type="text/javascript">
  window.affiliData = window.affiliData || [];function affili(){affiliData.push(arguments);}

  affili('create', 'YOUR ACCOUNT ID');
  affili('conversion', 'Unique Conversion Id', 'Conversion Amount', 'Commission Name');
</script>
```

Make sure to replace `YOUR ACCOUNT ID` with your actual account id.
- `Unique Commission Name` is a unique id that should be generated on your end - you need to replace this placeholder text by an actual tag or variable that will automatically inject the respective value on each conversion. It can be anything that is meaningful to you, and unique for each transaction: an order number, transaction number, etc. After a conversion has taken place, you can find this id alongside the conversion on our platform. This makes it very easy to cross-reference data on our platform with your own administration.
- `Conversion Amount` is the total value of the conversion. We use this value to calculate any percentage-based commissions you might have set up for your program. Be aware you need to replace the placeholder text in the code by the actual tag or variable that passes this data on your website, dynamically injecting a new value on each transaction.
- `Commission Name` is a unique name that was defined in the Affili commission's section. We use this to find the commission you have set up for your program. Be aware you also need to replace the placeholder text in the code by the correct name.