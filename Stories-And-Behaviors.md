# TDD Original Article

From Dan North's [TDD article](http://dannorth.net/introducing-bdd/).

## Feature (aka Story)
```
As a [X]
I want [Y-feature]
so that [Z-benefit]
```

### Place Order
```
As a Sales Manager,
I want Place Order services
So that I can check credit and reorder products
```


## Behavior (aka Scenario)
```
Given some initial context (the GIVEN),
   And other conditions,
When an EVENT occurs,
Then ensure some OUTCOME,
   And other outcomes.
```

### Place Order > Check Credit
```
Given a CustomerAccount with an assigned credit limit,
When an OrderIsPlaced
Then ensure OrderAccepted if credit limit is not exceeded
And ensure OrderRejected if the credit limit is exceeded
```
### Place Order > Reorder Products
```
Given Products with assigned reorder points
When an OrderIsShipped
Then ensure ProductsAreReordered iff the reorder points execeeds recomputed Units-Available
```

&nbsp;&nbsp;

# Behave Framework

This is a framework for defining and implementing tests as summarized below.  See [the Behave docs](https://behave.readthedocs.io/en/stable/tutorial.html).

## 1. Define `feature`

`.feature` files serve as as development / business user common understanding of ***testable requirements***.
For example, this project contains `place_order.feature`.

```
Feature: Place Order  # aka Story

  Scenario: Good Order Custom Service  # a Feature has 1 or more tests
     Given Customer Account: ALFKI                 # explicit presumed initial state
      When Good Order Placed                       # ie, issue this transaction
      Then Logic adjusts Balance (demo: chain up)  # what is tested
      Then Logic adusts Products Reordered
      Then Logic adjusts aggregates down on delete order
```

## 2. Code it

For example, this project contains `place_order.py`:

<details>
<summary>Python code like this....</summary>


&nbsp;
&nbsp;

```python

@given('Customer Account: ALFKI')
def step_impl(context):
    alfki_before = get_ALFLI()
    context.alfki_before = alfki_before
    pass

@when('Good Order Placed')
def step_impl(context):
    """
    We place an Order with an Order Detail.  It's one transaction.

    Note how the `Order.OrderTotal` and `Customer.Balance` are *adjusted* as Order Details are processed.
    Similarly, the `Product.UnitsShipped` is adjusted, and used to recompute `UnitsInStock`

    <figure><img src="https://github.com/valhuber/TDD/blob/main/images/declare-logic.png?raw=true"></figure>

    > **Key Take-away:** sum/count aggregates (e.g., `Customer.Balance`) automate ***chain up*** multi-table transactions.

    Inspect the log for __send mail__. 

    The `congratulate_sales_rep` event illustrates logic 
    [Extensibility](https://github.com/valhuber/LogicBank/wiki/Rule-Extensibility) 
    - using Python to provide logic not covered by rules, 
    like non-database operations such as sending email or messages.

    There are actually multiple kinds of events:

    * *Before* row logic
    * *After* row logic
    * On *commit,* after all row logic has completed (as here), so that your code "sees" the full logic results

    Events are passed the `row` and `old_row`, as well as `logic_row` which enables you to test the actual operation, chaining nest level, etc.

    You can set breakpoints in events, and inspect these.

    """
    scenario_name = 'Good Order Custom Service'
    add_order_uri = f'http://localhost:5656/api/ServicesEndPoint/add_order'
    add_order_args = {
        "meta": {
            "method": "add_order",
            "args": {
                "CustomerId": "ALFKI",
                "EmployeeId": 1,
                "Freight": 11,
                "OrderDetailList": [
                    {
                        "ProductId": 1,
                        "Quantity": 1,
                        "Discount": 0
                    },
                    {
                        "ProductId": 2,
                        "Quantity": 2,
                        "Discount": 0
                    }
                ]
            }
        }
    }
    test_utils.prt(f'\n\n\n{scenario_name} - verify adjustments...\n',\
        scenario_name)
    r = requests.post(url=add_order_uri, json=add_order_args)
    context.response_text = r.text

@then('Logic adjusts Balance (demo: chain up)')
def step_impl(context):
    before = context.alfki_before
    expected_adjustment = 56  # find this from inspecting data on test run
    after = get_ALFLI()
    context.alfki_after = after
    assert before.Balance + expected_adjustment == after.Balance, \
        f'On add, before balance {before.Balance} + {expected_adjustment} != new Balance {after.Balance}'
```

</details>

## 3. Run it

Behave calls your code, and reports the results.  You can call it using the command line:

```
cd test/api_logic_sserver_behave
behave  # or behave > behave.log
```

Or, use launch configuration: `Debug Behave Logic`.  You can set breakpoints in the file above.