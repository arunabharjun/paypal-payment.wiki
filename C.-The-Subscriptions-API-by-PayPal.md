# API references for subscription

For the following APIs, please follow the instructions given in [this page](https://github.com/arunabharjun/paypal-payment/wiki/B.-How-to-authenticate) on how to authenticate before proceeding with any of the following steps. [STRICTLY RECOMMENDED]

1. **Before creating a subscription, we need to have a subscription plan which has to be activated 1st before proceeding with any form of operations on subscriptions.**

    Create a Plan : [https://developer.paypal.com/docs/api/subscriptions/v1/#plans_create](https://developer.paypal.com/docs/api/subscriptions/v1/#plans_create)

    List Existing Plans : [https://developer.paypal.com/docs/api/subscriptions/v1/#plans_list](https://developer.paypal.com/docs/api/subscriptions/v1/#plans_list)

    Update Plan : [https://developer.paypal.com/docs/api/subscriptions/v1/#plans_patch](https://developer.paypal.com/docs/api/subscriptions/v1/#plans_patch)

    Get plan details by ID : [https://developer.paypal.com/docs/api/subscriptions/v1/#plans_get](https://developer.paypal.com/docs/api/subscriptions/v1/#plans_get)

2. **Now we can make operations like Activating & Deactivating a plan**

    Activate a plan : [https://developer.paypal.com/docs/api/subscriptions/v1/#plans_activate](https://developer.paypal.com/docs/api/subscriptions/v1/#plans_activate)

    Deactivate a plan : [https://developer.paypal.com/docs/api/subscriptions/v1/#plans_deactivate](https://developer.paypal.com/docs/api/subscriptions/v1/#plans_deactivate)

3. **Now we can get a user to subscribe to a plan which is active. 1st we need to create a subscription, activate it, and capture the payment for the subscription**

    Create Subscription : [https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_create](https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_create)

    Update Subscription : [https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_patch](https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_patch)

    Get Subscription details by ID : [https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_get](https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_get)

    Activate a subscription : [https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_activate](https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_activate)

    Cancel a subscription : [https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_cancel](https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_cancel)

    Capture payment by the user : [https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_capture](https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_capture)

4. **We can perform additional operations on a subscription if needed**

    Revise Plan / Quantity of Subscription : [https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_revise](https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_revise)

    Suspend a subscription : [https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_suspend](https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_suspend)

    List transactions performed for a subscription : [https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_transactions](https://developer.paypal.com/docs/api/subscriptions/v1/#subscriptions_transactions)