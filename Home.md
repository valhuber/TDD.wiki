# Feature: Application Integration  
  
  Scenario: GET Customer  
&emsp;&emsp;    Given Customer Account: ALFKI  
&emsp;&emsp;    When GET Customer API  
&emsp;&emsp;    Then ALFKI retrieved  
<details>
<summary>Click to see Logic</summary>


```
*** here is the code for T Customer ***
```
</details>
  
  Scenario: GET Department  
&emsp;&emsp;    Given Department TBD  
&emsp;&emsp;    When GET Department with SubDepartments API  
&emsp;&emsp;    Then SubDepartments returned  
<details>
<summary>Click to see Logic</summary>


```
*** here is the code for T Department ***
```
</details>
  
# Feature: Place Order  
  
  Scenario: Custom Service: add_order - good  
&emsp;&emsp;    Given Customer Account: ALFKI  
&emsp;&emsp;    When Good Order Placed  
&emsp;&emsp;    Then Balance Adjusted (demo: chain up)  
&emsp;&emsp;    Then Products Reordered  
<details>
<summary>Click to see Logic</summary>


```
*** here is the code for stom Service: add_order - good ***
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
Logic Phase:		ROW LOGIC(session=0x10dfcdf40) (sqlalchemy before_flush)			 - 2022-03-13 15:37:18,013 - logic_logger - INFO
..Order[None] {Insert - client} Id: None, CustomerId: ALFKI, EmployeeId: 1, OrderDate: None, RequiredDate: None, ShippedDate: None, ShipVia: None, Freight: 10, ShipName: None, ShipAddress: None, ShipCity: None, ShipRegion: None, ShipPostalCode: None, ShipCountry: None, AmountTotal: None, Country: None, City: None, Ready: None, OrderDetailCount: None  row: 0x10dfcddf0  session: 0x10dfcdf40 - 2022-03-13 15:37:18,014 - logic_logger - INFO
....Customer[ALFKI] {Update - Adjusting Customer: UnpaidOrderCount, OrderCount} Id: ALFKI, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Address: Obere Str. 57A, City: Berlin, Region: Western Europe, PostalCode: 12209, Country: Germany, Phone: 030-0074321, Fax: 030-0076545, Balance: 2102.0000000000, CreditLimit: 2300.0000000000, OrderCount:  [15-->] 16, UnpaidOrderCount:  [10-->] 11  row: 0x10de81fd0  session: 0x10dfcdf40 - 2022-03-13 15:37:18,020 - logic_logger - INFO
..OrderDetail[None] {Insert - client} Id: None, OrderId: None, ProductId: 1, UnitPrice: None, Quantity: 1111, Discount: 0, Amount: None, ShippedDate: None  row: 0x10ddb9df0  session: 0x10dfcdf40 - 2022-03-13 15:37:18,021 - logic_logger - INFO
..OrderDetail[None] {copy_rules for role: Product - UnitPrice} Id: None, OrderId: None, ProductId: 1, UnitPrice: 18.0000000000, Quantity: 1111, Discount: 0, Amount: None, ShippedDate: None  row: 0x10ddb9df0  session: 0x10dfcdf40 - 2022-03-13 15:37:18,023 - logic_logger - INFO
..OrderDetail[None] {Formula Amount} Id: None, OrderId: None, ProductId: 1, UnitPrice: 18.0000000000, Quantity: 1111, Discount: 0, Amount: 19998.0000000000, ShippedDate: None  row: 0x10ddb9df0  session: 0x10dfcdf40 - 2022-03-13 15:37:18,024 - logic_logger - INFO
....Product[1] {Update - Adjusting Product: UnitsShipped} Id: 1, ProductName: Chai, SupplierId: 1, CategoryId: 1, QuantityPerUnit: 10 boxes x 20 bags, UnitPrice: 18.0000000000, UnitsInStock: 39, UnitsOnOrder: 0, ReorderLevel: 10, Discontinued: 0, UnitsShipped:  [0-->] 1111  row: 0x10dfef280  session: 0x10dfcdf40 - 2022-03-13 15:37:18,024 - logic_logger - INFO
....Product[1] {Formula UnitsInStock} Id: 1, ProductName: Chai, SupplierId: 1, CategoryId: 1, QuantityPerUnit: 10 boxes x 20 bags, UnitPrice: 18.0000000000, UnitsInStock:  [39-->] -1072, UnitsOnOrder: 0, ReorderLevel: 10, Discontinued: 0, UnitsShipped:  [0-->] 1111  row: 0x10dfef280  session: 0x10dfcdf40 - 2022-03-13 15:37:18,025 - logic_logger - INFO
....Order[None] {Update - Adjusting Order: AmountTotal, OrderDetailCount} Id: None, CustomerId: ALFKI, EmployeeId: 1, OrderDate: None, RequiredDate: None, ShippedDate: None, ShipVia: None, Freight: 10, ShipName: None, ShipAddress: None, ShipCity: None, ShipRegion: None, ShipPostalCode: None, ShipCountry: None, AmountTotal:  [None-->] 19998.0000000000, Country: None, City: None, Ready: None, OrderDetailCount:  [None-->] 1  row: 0x10dfcddf0  session: 0x10dfcdf40 - 2022-03-13 15:37:18,027 - logic_logger - INFO
......Customer[ALFKI] {Update - Adjusting Customer: Balance} Id: ALFKI, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Address: Obere Str. 57A, City: Berlin, Region: Western Europe, PostalCode: 12209, Country: Germany, Phone: 030-0074321, Fax: 030-0076545, Balance:  [2102.0000000000-->] 22100.0000000000, CreditLimit: 2300.0000000000, OrderCount: 16, UnpaidOrderCount: 11  row: 0x10de81fd0  session: 0x10dfcdf40 - 2022-03-13 15:37:18,028 - logic_logger - INFO
......Customer[ALFKI] {Constraint Failure: balance (22100.0000000000) exceeds credit (2300.0000000000)} Id: ALFKI, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Address: Obere Str. 57A, City: Berlin, Region: Western Europe, PostalCode: 12209, Country: Germany, Phone: 030-0074321, Fax: 030-0076545, Balance:  [2102.0000000000-->] 22100.0000000000, CreditLimit: 2300.0000000000, OrderCount: 16, UnpaidOrderCount: 11  row: 0x10de81fd0  session: 0x10dfcdf40 - 2022-03-13 15:37:18,029 - logic_logger - INFO

Rules Fired: - 2022-03-13 15:37:18,029 - logic_logger - INFO
  1. Derive Customer.Balance as Sum(Order.AmountTotal Where <function declare_logic.<locals>.<lambda> at 0x10da63550>) - 2022-03-13 15:37:18,029 - logic_logger - INFO
  2. Derive Product.UnitsShipped as Sum(OrderDetail.Quantity Where <function declare_logic.<locals>.<lambda> at 0x10da63e50>) - 2022-03-13 15:37:18,029 - logic_logger - INFO
  3. Derive OrderDetail.UnitPrice as Copy(Product.UnitPrice) - 2022-03-13 15:37:18,029 - logic_logger - INFO
  4. Derive Product.UnitsInStock as Formula (1): <function> - 2022-03-13 15:37:18,029 - logic_logger - INFO
  5. Derive OrderDetail.Amount as Formula (1): as_expression=lambda row: row.UnitPrice * row.Qua [...] - 2022-03-13 15:37:18,029 - logic_logger - INFO
  6. Derive Order.AmountTotal as Sum(OrderDetail.Amount Where None) - 2022-03-13 15:37:18,029 - logic_logger - INFO
  7. Derive Customer.OrderCount as Count(<class 'database.models.Order'> Where None) - 2022-03-13 15:37:18,029 - logic_logger - INFO
  8. Derive Customer.UnpaidOrderCount as Count(<class 'database.models.Order'> Where <function declare_logic.<locals>.<lambda> at 0x10da63f70>) - 2022-03-13 15:37:18,029 - logic_logger - INFO
  9. Constraint Function: None  - 2022-03-13 15:37:18,030 - logic_logger - INFO
  10. Derive Order.OrderDetailCount as Count(<class 'database.models.OrderDetail'> Where None) - 2022-03-13 15:37:18,030 - logic_logger - INFO
  11. Derive OrderDetail.ShippedDate as Formula (2): row.Order.ShippedDate - 2022-03-13 15:37:18,030 - logic_logger - INFO

 - 2022-03-13 15:37:18,030 - logic_logger - INFO
Logic Phase:		ROW LOGIC(session=0x10e0ce730) (sqlalchemy before_flush)			 - 2022-03-13 15:37:33,362 - logic_logger - INFO
..Order[None] {Insert - client} Id: None, CustomerId: ALFKI, EmployeeId: 1, OrderDate: None, RequiredDate: None, ShippedDate: None, ShipVia: None, Freight: 10, ShipName: None, ShipAddress: None, ShipCity: None, ShipRegion: None, ShipPostalCode: None, ShipCountry: None, AmountTotal: None, Country: None, City: None, Ready: None, OrderDetailCount: None  row: 0x10e0cea60  session: 0x10e0ce730 - 2022-03-13 15:37:33,363 - logic_logger - INFO
....Customer[ALFKI] {Update - Adjusting Customer: UnpaidOrderCount, OrderCount} Id: ALFKI, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Address: Obere Str. 57A, City: Berlin, Region: Western Europe, PostalCode: 12209, Country: Germany, Phone: 030-0074321, Fax: 030-0076545, Balance: 2102.0000000000, CreditLimit: 2300.0000000000, OrderCount:  [15-->] 16, UnpaidOrderCount:  [10-->] 11  row: 0x10e0cfac0  session: 0x10e0ce730 - 2022-03-13 15:37:33,366 - logic_logger - INFO
..OrderDetail[None] {Insert - client} Id: None, OrderId: None, ProductId: 1, UnitPrice: None, Quantity: 1111, Discount: 0, Amount: None, ShippedDate: None  row: 0x10e0cee20  session: 0x10e0ce730 - 2022-03-13 15:37:33,367 - logic_logger - INFO
..OrderDetail[None] {copy_rules for role: Product - UnitPrice} Id: None, OrderId: None, ProductId: 1, UnitPrice: 18.0000000000, Quantity: 1111, Discount: 0, Amount: None, ShippedDate: None  row: 0x10e0cee20  session: 0x10e0ce730 - 2022-03-13 15:37:33,368 - logic_logger - INFO
..OrderDetail[None] {Formula Amount} Id: None, OrderId: None, ProductId: 1, UnitPrice: 18.0000000000, Quantity: 1111, Discount: 0, Amount: 19998.0000000000, ShippedDate: None  row: 0x10e0cee20  session: 0x10e0ce730 - 2022-03-13 15:37:33,368 - logic_logger - INFO
....Product[1] {Update - Adjusting Product: UnitsShipped} Id: 1, ProductName: Chai, SupplierId: 1, CategoryId: 1, QuantityPerUnit: 10 boxes x 20 bags, UnitPrice: 18.0000000000, UnitsInStock: 39, UnitsOnOrder: 0, ReorderLevel: 10, Discontinued: 0, UnitsShipped:  [0-->] 1111  row: 0x10dfab550  session: 0x10e0ce730 - 2022-03-13 15:37:33,369 - logic_logger - INFO
....Product[1] {Formula UnitsInStock} Id: 1, ProductName: Chai, SupplierId: 1, CategoryId: 1, QuantityPerUnit: 10 boxes x 20 bags, UnitPrice: 18.0000000000, UnitsInStock:  [39-->] -1072, UnitsOnOrder: 0, ReorderLevel: 10, Discontinued: 0, UnitsShipped:  [0-->] 1111  row: 0x10dfab550  session: 0x10e0ce730 - 2022-03-13 15:37:33,369 - logic_logger - INFO
....Order[None] {Update - Adjusting Order: AmountTotal, OrderDetailCount} Id: None, CustomerId: ALFKI, EmployeeId: 1, OrderDate: None, RequiredDate: None, ShippedDate: None, ShipVia: None, Freight: 10, ShipName: None, ShipAddress: None, ShipCity: None, ShipRegion: None, ShipPostalCode: None, ShipCountry: None, AmountTotal:  [None-->] 19998.0000000000, Country: None, City: None, Ready: None, OrderDetailCount:  [None-->] 1  row: 0x10e0cea60  session: 0x10e0ce730 - 2022-03-13 15:37:33,370 - logic_logger - INFO
......Customer[ALFKI] {Update - Adjusting Customer: Balance} Id: ALFKI, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Address: Obere Str. 57A, City: Berlin, Region: Western Europe, PostalCode: 12209, Country: Germany, Phone: 030-0074321, Fax: 030-0076545, Balance:  [2102.0000000000-->] 22100.0000000000, CreditLimit: 2300.0000000000, OrderCount: 16, UnpaidOrderCount: 11  row: 0x10e0cfac0  session: 0x10e0ce730 - 2022-03-13 15:37:33,371 - logic_logger - INFO
......Customer[ALFKI] {Constraint Failure: balance (22100.0000000000) exceeds credit (2300.0000000000)} Id: ALFKI, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Address: Obere Str. 57A, City: Berlin, Region: Western Europe, PostalCode: 12209, Country: Germany, Phone: 030-0074321, Fax: 030-0076545, Balance:  [2102.0000000000-->] 22100.0000000000, CreditLimit: 2300.0000000000, OrderCount: 16, UnpaidOrderCount: 11  row: 0x10e0cfac0  session: 0x10e0ce730 - 2022-03-13 15:37:33,372 - logic_logger - INFO

Rules Fired: - 2022-03-13 15:37:33,372 - logic_logger - INFO
  1. Derive Customer.Balance as Sum(Order.AmountTotal Where <function declare_logic.<locals>.<lambda> at 0x10da63550>) - 2022-03-13 15:37:33,372 - logic_logger - INFO
  2. Derive Product.UnitsShipped as Sum(OrderDetail.Quantity Where <function declare_logic.<locals>.<lambda> at 0x10da63e50>) - 2022-03-13 15:37:33,372 - logic_logger - INFO
  3. Derive OrderDetail.UnitPrice as Copy(Product.UnitPrice) - 2022-03-13 15:37:33,372 - logic_logger - INFO
  4. Derive Product.UnitsInStock as Formula (1): <function> - 2022-03-13 15:37:33,372 - logic_logger - INFO
  5. Derive OrderDetail.Amount as Formula (1): as_expression=lambda row: row.UnitPrice * row.Qua [...] - 2022-03-13 15:37:33,372 - logic_logger - INFO
  6. Derive Order.AmountTotal as Sum(OrderDetail.Amount Where None) - 2022-03-13 15:37:33,372 - logic_logger - INFO
  7. Derive Customer.OrderCount as Count(<class 'database.models.Order'> Where None) - 2022-03-13 15:37:33,372 - logic_logger - INFO
  8. Derive Customer.UnpaidOrderCount as Count(<class 'database.models.Order'> Where <function declare_logic.<locals>.<lambda> at 0x10da63f70>) - 2022-03-13 15:37:33,372 - logic_logger - INFO
  9. Constraint Function: None  - 2022-03-13 15:37:33,372 - logic_logger - INFO
  10. Derive Order.OrderDetailCount as Count(<class 'database.models.OrderDetail'> Where None) - 2022-03-13 15:37:33,373 - logic_logger - INFO
  11. Derive OrderDetail.ShippedDate as Formula (2): row.Order.ShippedDate - 2022-03-13 15:37:33,373 - logic_logger - INFO

 - 2022-03-13 15:37:33,373 - logic_logger - INFO
Logic Phase:		ROW LOGIC(session=0x107631f40) (sqlalchemy before_flush)			 - 2022-03-13 16:04:52,663 - logic_logger - INFO
..Order[None] {Insert - client} Id: None, CustomerId: ALFKI, EmployeeId: 1, OrderDate: None, RequiredDate: None, ShippedDate: None, ShipVia: None, Freight: 10, ShipName: None, ShipAddress: None, ShipCity: None, ShipRegion: None, ShipPostalCode: None, ShipCountry: None, AmountTotal: None, Country: None, City: None, Ready: None, OrderDetailCount: None  row: 0x107631df0  session: 0x107631f40 - 2022-03-13 16:04:52,663 - logic_logger - INFO
....Customer[ALFKI] {Update - Adjusting Customer: UnpaidOrderCount, OrderCount} Id: ALFKI, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Address: Obere Str. 57A, City: Berlin, Region: Western Europe, PostalCode: 12209, Country: Germany, Phone: 030-0074321, Fax: 030-0076545, Balance: 2102.0000000000, CreditLimit: 2300.0000000000, OrderCount:  [15-->] 16, UnpaidOrderCount:  [10-->] 11  row: 0x1076a3fd0  session: 0x107631f40 - 2022-03-13 16:04:52,669 - logic_logger - INFO
..OrderDetail[None] {Insert - client} Id: None, OrderId: None, ProductId: 1, UnitPrice: None, Quantity: 1111, Discount: 0, Amount: None, ShippedDate: None  row: 0x107717df0  session: 0x107631f40 - 2022-03-13 16:04:52,670 - logic_logger - INFO
..OrderDetail[None] {copy_rules for role: Product - UnitPrice} Id: None, OrderId: None, ProductId: 1, UnitPrice: 18.0000000000, Quantity: 1111, Discount: 0, Amount: None, ShippedDate: None  row: 0x107717df0  session: 0x107631f40 - 2022-03-13 16:04:52,672 - logic_logger - INFO
..OrderDetail[None] {Formula Amount} Id: None, OrderId: None, ProductId: 1, UnitPrice: 18.0000000000, Quantity: 1111, Discount: 0, Amount: 19998.0000000000, ShippedDate: None  row: 0x107717df0  session: 0x107631f40 - 2022-03-13 16:04:52,672 - logic_logger - INFO
....Product[1] {Update - Adjusting Product: UnitsShipped} Id: 1, ProductName: Chai, SupplierId: 1, CategoryId: 1, QuantityPerUnit: 10 boxes x 20 bags, UnitPrice: 18.0000000000, UnitsInStock: 39, UnitsOnOrder: 0, ReorderLevel: 10, Discontinued: 0, UnitsShipped:  [0-->] 1111  row: 0x10774d280  session: 0x107631f40 - 2022-03-13 16:04:52,673 - logic_logger - INFO
....Product[1] {Formula UnitsInStock} Id: 1, ProductName: Chai, SupplierId: 1, CategoryId: 1, QuantityPerUnit: 10 boxes x 20 bags, UnitPrice: 18.0000000000, UnitsInStock:  [39-->] -1072, UnitsOnOrder: 0, ReorderLevel: 10, Discontinued: 0, UnitsShipped:  [0-->] 1111  row: 0x10774d280  session: 0x107631f40 - 2022-03-13 16:04:52,673 - logic_logger - INFO
....Order[None] {Update - Adjusting Order: AmountTotal, OrderDetailCount} Id: None, CustomerId: ALFKI, EmployeeId: 1, OrderDate: None, RequiredDate: None, ShippedDate: None, ShipVia: None, Freight: 10, ShipName: None, ShipAddress: None, ShipCity: None, ShipRegion: None, ShipPostalCode: None, ShipCountry: None, AmountTotal:  [None-->] 19998.0000000000, Country: None, City: None, Ready: None, OrderDetailCount:  [None-->] 1  row: 0x107631df0  session: 0x107631f40 - 2022-03-13 16:04:52,675 - logic_logger - INFO
......Customer[ALFKI] {Update - Adjusting Customer: Balance} Id: ALFKI, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Address: Obere Str. 57A, City: Berlin, Region: Western Europe, PostalCode: 12209, Country: Germany, Phone: 030-0074321, Fax: 030-0076545, Balance:  [2102.0000000000-->] 22100.0000000000, CreditLimit: 2300.0000000000, OrderCount: 16, UnpaidOrderCount: 11  row: 0x1076a3fd0  session: 0x107631f40 - 2022-03-13 16:04:52,676 - logic_logger - INFO
......Customer[ALFKI] {Constraint Failure: balance (22100.0000000000) exceeds credit (2300.0000000000)} Id: ALFKI, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Address: Obere Str. 57A, City: Berlin, Region: Western Europe, PostalCode: 12209, Country: Germany, Phone: 030-0074321, Fax: 030-0076545, Balance:  [2102.0000000000-->] 22100.0000000000, CreditLimit: 2300.0000000000, OrderCount: 16, UnpaidOrderCount: 11  row: 0x1076a3fd0  session: 0x107631f40 - 2022-03-13 16:04:52,677 - logic_logger - INFO

Rules Fired: - 2022-03-13 16:04:52,677 - logic_logger - INFO
  1. Derive Customer.Balance as Sum(Order.AmountTotal Where <function declare_logic.<locals>.<lambda> at 0x1071c1550>) - 2022-03-13 16:04:52,677 - logic_logger - INFO
  2. Derive Product.UnitsShipped as Sum(OrderDetail.Quantity Where <function declare_logic.<locals>.<lambda> at 0x1071c1e50>) - 2022-03-13 16:04:52,677 - logic_logger - INFO
  3. Derive OrderDetail.UnitPrice as Copy(Product.UnitPrice) - 2022-03-13 16:04:52,677 - logic_logger - INFO
  4. Derive Product.UnitsInStock as Formula (1): <function> - 2022-03-13 16:04:52,677 - logic_logger - INFO
  5. Derive OrderDetail.Amount as Formula (1): as_expression=lambda row: row.UnitPrice * row.Qua [...] - 2022-03-13 16:04:52,677 - logic_logger - INFO
  6. Derive Order.AmountTotal as Sum(OrderDetail.Amount Where None) - 2022-03-13 16:04:52,677 - logic_logger - INFO
  7. Derive Customer.OrderCount as Count(<class 'database.models.Order'> Where None) - 2022-03-13 16:04:52,677 - logic_logger - INFO
  8. Derive Customer.UnpaidOrderCount as Count(<class 'database.models.Order'> Where <function declare_logic.<locals>.<lambda> at 0x1071c1f70>) - 2022-03-13 16:04:52,677 - logic_logger - INFO
  9. Constraint Function: None  - 2022-03-13 16:04:52,677 - logic_logger - INFO
  10. Derive Order.OrderDetailCount as Count(<class 'database.models.OrderDetail'> Where None) - 2022-03-13 16:04:52,677 - logic_logger - INFO
  11. Derive OrderDetail.ShippedDate as Formula (2): row.Order.ShippedDate - 2022-03-13 16:04:52,677 - logic_logger - INFO

 - 2022-03-13 16:04:52,677 - logic_logger - INFO
Logic Phase:		ROW LOGIC(session=0x1115eef40) (sqlalchemy before_flush)			 - 2022-03-13 16:14:10,102 - logic_logger - INFO
..Order[None] {Insert - client} Id: None, CustomerId: ALFKI, EmployeeId: 1, OrderDate: None, RequiredDate: None, ShippedDate: None, ShipVia: None, Freight: 10, ShipName: None, ShipAddress: None, ShipCity: None, ShipRegion: None, ShipPostalCode: None, ShipCountry: None, AmountTotal: None, Country: None, City: None, Ready: None, OrderDetailCount: None  row: 0x1115eedf0  session: 0x1115eef40 - 2022-03-13 16:14:10,103 - logic_logger - INFO
....Customer[ALFKI] {Update - Adjusting Customer: UnpaidOrderCount, OrderCount} Id: ALFKI, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Address: Obere Str. 57A, City: Berlin, Region: Western Europe, PostalCode: 12209, Country: Germany, Phone: 030-0074321, Fax: 030-0076545, Balance: 2102.0000000000, CreditLimit: 2300.0000000000, OrderCount:  [15-->] 16, UnpaidOrderCount:  [10-->] 11  row: 0x11161dfd0  session: 0x1115eef40 - 2022-03-13 16:14:10,109 - logic_logger - INFO
..OrderDetail[None] {Insert - client} Id: None, OrderId: None, ProductId: 1, UnitPrice: None, Quantity: 1111, Discount: 0, Amount: None, ShippedDate: None  row: 0x111658df0  session: 0x1115eef40 - 2022-03-13 16:14:10,110 - logic_logger - INFO
..OrderDetail[None] {copy_rules for role: Product - UnitPrice} Id: None, OrderId: None, ProductId: 1, UnitPrice: 18.0000000000, Quantity: 1111, Discount: 0, Amount: None, ShippedDate: None  row: 0x111658df0  session: 0x1115eef40 - 2022-03-13 16:14:10,113 - logic_logger - INFO
..OrderDetail[None] {Formula Amount} Id: None, OrderId: None, ProductId: 1, UnitPrice: 18.0000000000, Quantity: 1111, Discount: 0, Amount: 19998.0000000000, ShippedDate: None  row: 0x111658df0  session: 0x1115eef40 - 2022-03-13 16:14:10,113 - logic_logger - INFO
....Product[1] {Update - Adjusting Product: UnitsShipped} Id: 1, ProductName: Chai, SupplierId: 1, CategoryId: 1, QuantityPerUnit: 10 boxes x 20 bags, UnitPrice: 18.0000000000, UnitsInStock: 39, UnitsOnOrder: 0, ReorderLevel: 10, Discontinued: 0, UnitsShipped:  [0-->] 1111  row: 0x11170a280  session: 0x1115eef40 - 2022-03-13 16:14:10,113 - logic_logger - INFO
....Product[1] {Formula UnitsInStock} Id: 1, ProductName: Chai, SupplierId: 1, CategoryId: 1, QuantityPerUnit: 10 boxes x 20 bags, UnitPrice: 18.0000000000, UnitsInStock:  [39-->] -1072, UnitsOnOrder: 0, ReorderLevel: 10, Discontinued: 0, UnitsShipped:  [0-->] 1111  row: 0x11170a280  session: 0x1115eef40 - 2022-03-13 16:14:10,114 - logic_logger - INFO
....Order[None] {Update - Adjusting Order: AmountTotal, OrderDetailCount} Id: None, CustomerId: ALFKI, EmployeeId: 1, OrderDate: None, RequiredDate: None, ShippedDate: None, ShipVia: None, Freight: 10, ShipName: None, ShipAddress: None, ShipCity: None, ShipRegion: None, ShipPostalCode: None, ShipCountry: None, AmountTotal:  [None-->] 19998.0000000000, Country: None, City: None, Ready: None, OrderDetailCount:  [None-->] 1  row: 0x1115eedf0  session: 0x1115eef40 - 2022-03-13 16:14:10,116 - logic_logger - INFO
......Customer[ALFKI] {Update - Adjusting Customer: Balance} Id: ALFKI, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Address: Obere Str. 57A, City: Berlin, Region: Western Europe, PostalCode: 12209, Country: Germany, Phone: 030-0074321, Fax: 030-0076545, Balance:  [2102.0000000000-->] 22100.0000000000, CreditLimit: 2300.0000000000, OrderCount: 16, UnpaidOrderCount: 11  row: 0x11161dfd0  session: 0x1115eef40 - 2022-03-13 16:14:10,117 - logic_logger - INFO
......Customer[ALFKI] {Constraint Failure: balance (22100.0000000000) exceeds credit (2300.0000000000)} Id: ALFKI, CompanyName: Alfreds Futterkiste, ContactName: Maria Anders, ContactTitle: Sales Representative, Address: Obere Str. 57A, City: Berlin, Region: Western Europe, PostalCode: 12209, Country: Germany, Phone: 030-0074321, Fax: 030-0076545, Balance:  [2102.0000000000-->] 22100.0000000000, CreditLimit: 2300.0000000000, OrderCount: 16, UnpaidOrderCount: 11  row: 0x11161dfd0  session: 0x1115eef40 - 2022-03-13 16:14:10,117 - logic_logger - INFO

Rules Fired: - 2022-03-13 16:14:10,118 - logic_logger - INFO
  1. Derive Customer.Balance as Sum(Order.AmountTotal Where <function declare_logic.<locals>.<lambda> at 0x11117e550>) - 2022-03-13 16:14:10,118 - logic_logger - INFO
  2. Derive OrderDetail.Amount as Formula (1): as_expression=lambda row: row.UnitPrice * row.Qua [...] - 2022-03-13 16:14:10,118 - logic_logger - INFO
  3. Derive Product.UnitsShipped as Sum(OrderDetail.Quantity Where <function declare_logic.<locals>.<lambda> at 0x11117ee50>) - 2022-03-13 16:14:10,118 - logic_logger - INFO
  4. Derive OrderDetail.UnitPrice as Copy(Product.UnitPrice) - 2022-03-13 16:14:10,118 - logic_logger - INFO
  5. Derive Product.UnitsInStock as Formula (1): <function> - 2022-03-13 16:14:10,118 - logic_logger - INFO
  6. Derive Customer.OrderCount as Count(<class 'database.models.Order'> Where None) - 2022-03-13 16:14:10,118 - logic_logger - INFO
  7. Derive Customer.UnpaidOrderCount as Count(<class 'database.models.Order'> Where <function declare_logic.<locals>.<lambda> at 0x11117ef70>) - 2022-03-13 16:14:10,118 - logic_logger - INFO
  8. Derive Order.AmountTotal as Sum(OrderDetail.Amount Where None) - 2022-03-13 16:14:10,118 - logic_logger - INFO
  9. Constraint Function: None  - 2022-03-13 16:14:10,118 - logic_logger - INFO
  10. Derive Order.OrderDetailCount as Count(<class 'database.models.OrderDetail'> Where None) - 2022-03-13 16:14:10,118 - logic_logger - INFO
  11. Derive OrderDetail.ShippedDate as Formula (2): row.Order.ShippedDate - 2022-03-13 16:14:10,119 - logic_logger - INFO

 - 2022-03-13 16:14:10,119 - logic_logger - INFO

```
</details>
  
  Scenario: Custom Service: add_order - bad  
&emsp;&emsp;    Given Customer Account: ALFKI  
&emsp;&emsp;    When Order Placed with excessive quantity  
&emsp;&emsp;    Then Rejected per Credit Limit  
 
  
1 feature passed, 1 failed, 0 skipped  
3 scenarios passed, 1 failed, 0 skipped  
12 steps passed, 1 failed, 0 skipped, 0 undefined  
Took 0m0.036s  