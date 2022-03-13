Welcome to the TDD wiki!

Test Results

(venv) val@Vals-MacBook-Pro-16 behave % behave

Feature: Application Integration # features/api.feature:1

  Scenario: GET Customer          # features/api.feature:3   
    Given Customer Account: ALFKI # features/steps/api.py:7 0.000s  
&nbsp;&nbsp;&nbsp;&nbsp; When GET Customer API         # features/steps/api.py:11 0.025s  
&emsp;&emsp;&emsp;&emsp;Then ALFKI retrieved          # features/steps/api.py:23 0.000s

  Scenario: GET Department                      # features/api.feature:9
    Given Department TBD                        # features/steps/api.py:29 0.000s
    When GET Department with SubDepartments API # features/steps/api.py:33 0.000s
    Then SubDepartments returned                # features/steps/api.py:37 0.000s

Feature: Place Order # features/place_order.feature:1

  Scenario: Custom Service: add_order - good  # features/place_order.feature:3
    Given Customer Account: ALFKI             # features/steps/api.py:7 0.000s
    When Good Order Placed                    # features/steps/place_order.py:6 0.000s
    Then Balance Adjusted (demo: chain up)    # features/steps/place_order.py:10 0.000s
    Then Products Reordered                   # features/steps/place_order.py:14 0.000s

  Scenario: Custom Service: add_order - bad   # features/place_order.feature:10
    Given Customer Account: ALFKI             # features/steps/api.py:7 0.000s
    When Order Placed with excessive quantity # features/steps/place_order.py:19 0.031s
    Then Rejected per Credit Limit            # features/steps/place_order.py:52 0.000s
    Then And Test                             # features/steps/place_order.py:59 0.000s

2 features passed, 0 failed, 0 skipped
4 scenarios passed, 0 failed, 0 skipped
14 steps passed, 0 failed, 0 skipped, 0 undefined
Took 0m0.057s
(venv) val@Vals-MacBook-Pro-16 behave % 


## Big Bad Order

```log
 - 2022-03-13 08:45:44,575 - logic_logger - INFO
Logic Phase:		ROW LOGIC(session=0x105c7ef40) (sqlalchemy before_flush)			 - 2022-03-13 11:08:20,925 - logic_logger - INFO
..Order[None] {Insert - client} Id: None, CustomerId: ALFKI, EmployeeId: 1, OrderDate: None, RequiredDate: None, ShippedDate: None, ShipVia: None, Freight: 10, ShipName: None, ShipAddress: None, ShipCity: None, ShipRegion: None, ShipPostalCode: None, ShipCountry: None, AmountTotal: None, Country: None, City: None, Ready: None, OrderDetailCount: None  row: 0x105c7edf0  session: 0x105c7ef40 - 2022-03-13 11:08:20,925 - logic_logger - INFO
....Customer[ALFKI] {Update - Adjusting Customer: UnpaidOrderCount, OrderCount} Id: ALFKI, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Address: Obere Str. 57A, City: Berlin, Region: Western Europe, PostalCode: 12209, Country: Germany, Phone: 030-0074321, Fax: 030-0076545, Balance: 2102.0000000000, CreditLimit: 2300.0000000000, OrderCount:  [15-->] 16, UnpaidOrderCount:  [10-->] 11  row: 0x105cacfd0  session: 0x105c7ef40 - 2022-03-13 11:08:20,931 - logic_logger - INFO
..OrderDetail[None] {Insert - client} Id: None, OrderId: None, ProductId: 1, UnitPrice: None, Quantity: 1111, Discount: 0, Amount: None, ShippedDate: None  row: 0x105d63df0  session: 0x105c7ef40 - 2022-03-13 11:08:20,932 - logic_logger - INFO
..OrderDetail[None] {copy_rules for role: Product - UnitPrice} Id: None, OrderId: None, ProductId: 1, UnitPrice: 18.0000000000, Quantity: 1111, Discount: 0, Amount: None, ShippedDate: None  row: 0x105d63df0  session: 0x105c7ef40 - 2022-03-13 11:08:20,934 - logic_logger - INFO
..OrderDetail[None] {Formula Amount} Id: None, OrderId: None, ProductId: 1, UnitPrice: 18.0000000000, Quantity: 1111, Discount: 0, Amount: 19998.0000000000, ShippedDate: None  row: 0x105d63df0  session: 0x105c7ef40 - 2022-03-13 11:08:20,934 - logic_logger - INFO
....Product[1] {Update - Adjusting Product: UnitsShipped} Id: 1, ProductName: Chai, SupplierId: 1, CategoryId: 1, QuantityPerUnit: 10 boxes x 20 bags, UnitPrice: 18.0000000000, UnitsInStock: 39, UnitsOnOrder: 0, ReorderLevel: 10, Discontinued: 0, UnitsShipped:  [0-->] 1111  row: 0x105d99280  session: 0x105c7ef40 - 2022-03-13 11:08:20,935 - logic_logger - INFO
....Product[1] {Formula UnitsInStock} Id: 1, ProductName: Chai, SupplierId: 1, CategoryId: 1, QuantityPerUnit: 10 boxes x 20 bags, UnitPrice: 18.0000000000, UnitsInStock:  [39-->] -1072, UnitsOnOrder: 0, ReorderLevel: 10, Discontinued: 0, UnitsShipped:  [0-->] 1111  row: 0x105d99280  session: 0x105c7ef40 - 2022-03-13 11:08:20,935 - logic_logger - INFO
....Order[None] {Update - Adjusting Order: AmountTotal, OrderDetailCount} Id: None, CustomerId: ALFKI, EmployeeId: 1, OrderDate: None, RequiredDate: None, ShippedDate: None, ShipVia: None, Freight: 10, ShipName: None, ShipAddress: None, ShipCity: None, ShipRegion: None, ShipPostalCode: None, ShipCountry: None, AmountTotal:  [None-->] 19998.0000000000, Country: None, City: None, Ready: None, OrderDetailCount:  [None-->] 1  row: 0x105c7edf0  session: 0x105c7ef40 - 2022-03-13 11:08:20,937 - logic_logger - INFO
......Customer[ALFKI] {Update - Adjusting Customer: Balance} Id: ALFKI, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Address: Obere Str. 57A, City: Berlin, Region: Western Europe, PostalCode: 12209, Country: Germany, Phone: 030-0074321, Fax: 030-0076545, Balance:  [2102.0000000000-->] 22100.0000000000, CreditLimit: 2300.0000000000, OrderCount: 16, UnpaidOrderCount: 11  row: 0x105cacfd0  session: 0x105c7ef40 - 2022-03-13 11:08:20,938 - logic_logger - INFO
......Customer[ALFKI] {Constraint Failure: balance (22100.0000000000) exceeds credit (2300.0000000000)} Id: ALFKI, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Address: Obere Str. 57A, City: Berlin, Region: Western Europe, PostalCode: 12209, Country: Germany, Phone: 030-0074321, Fax: 030-0076545, Balance:  [2102.0000000000-->] 22100.0000000000, CreditLimit: 2300.0000000000, OrderCount: 16, UnpaidOrderCount: 11  row: 0x105cacfd0  session: 0x105c7ef40 - 2022-03-13 11:08:20,939 - logic_logger - INFO

Rules Fired: - 2022-03-13 11:08:20,939 - logic_logger - INFO
  1. Derive Customer.Balance as Sum(Order.AmountTotal Where <function declare_logic.<locals>.<lambda> at 0x10580d550>) - 2022-03-13 11:08:20,939 - logic_logger - INFO
  2. Derive Product.UnitsShipped as Sum(OrderDetail.Quantity Where <function declare_logic.<locals>.<lambda> at 0x10580de50>) - 2022-03-13 11:08:20,939 - logic_logger - INFO
  3. Derive OrderDetail.UnitPrice as Copy(Product.UnitPrice) - 2022-03-13 11:08:20,939 - logic_logger - INFO
  4. Derive Product.UnitsInStock as Formula (1): <function> - 2022-03-13 11:08:20,939 - logic_logger - INFO
  5. Derive OrderDetail.Amount as Formula (1): as_expression=lambda row: row.UnitPrice * row.Qua [...] - 2022-03-13 11:08:20,940 - logic_logger - INFO
  6. Derive Order.AmountTotal as Sum(OrderDetail.Amount Where None) - 2022-03-13 11:08:20,940 - logic_logger - INFO
  7. Derive Customer.OrderCount as Count(<class 'database.models.Order'> Where None) - 2022-03-13 11:08:20,940 - logic_logger - INFO
  8. Derive Customer.UnpaidOrderCount as Count(<class 'database.models.Order'> Where <function declare_logic.<locals>.<lambda> at 0x10580df70>) - 2022-03-13 11:08:20,940 - logic_logger - INFO
  9. Constraint Function: None  - 2022-03-13 11:08:20,940 - logic_logger - INFO
  10. Derive Order.OrderDetailCount as Count(<class 'database.models.OrderDetail'> Where None) - 2022-03-13 11:08:20,940 - logic_logger - INFO
  11. Derive OrderDetail.ShippedDate as Formula (2): row.Order.ShippedDate - 2022-03-13 11:08:20,940 - logic_logger - INFO

 - 2022-03-13 11:08:20,940 - logic_logger - INFO
```
