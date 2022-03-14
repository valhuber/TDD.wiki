&nbsp;
&nbsp;
# Feature: Application Integration  
  
&nbsp;
&nbsp;
##   Scenario: GET Customer          # features/api.feature:3

&emsp;  Scenario: GET Customer  
&emsp;&emsp;    Given Customer Account: ALFKI  
&emsp;&emsp;    When GET Customer API  
&emsp;&emsp;    Then ALFKI retrieved  
<details>
<summary>Click to see Logic</summary>


```
*** here is the code for io: GET Customer ***
```
</details>
  
&nbsp;
&nbsp;
##   Scenario: GET Department                      # features/api.feature:9

&emsp;  Scenario: GET Department  
&emsp;&emsp;    Given Department TBD  
&emsp;&emsp;    When GET Department with SubDepartments API  
&emsp;&emsp;    Then SubDepartments returned  
<details>
<summary>Click to see Logic</summary>


```
*** here is the code for io: GET Department ***
```
</details>
  
&nbsp;
&nbsp;
# Feature: Place Order  
  
&nbsp;
&nbsp;
##   Scenario: Custom Service: add_order - good  # features/place_order.feature:3

&emsp;  Scenario: Custom Service: add_order - good  
&emsp;&emsp;    Given Customer Account: ALFKI  
&emsp;&emsp;    When Good Order Placed  
&emsp;&emsp;    Then Balance Adjusted (demo: chain up)  
&emsp;&emsp;    Then Products Reordered  
<details>
<summary>Click to see Logic</summary>


```
*** here is the code for io: Custom Service: add_order - good ***
```
</details>
  
&nbsp;
&nbsp;
##   Scenario: Custom Service: add_order - bad   # features/place_order.feature:10

&emsp;  Scenario: Custom Service: add_order - bad  
&emsp;&emsp;    Given Customer Account: ALFKI  
&emsp;&emsp;    When Order Placed with excessive quantity  
&emsp;&emsp;    Then Rejected per Credit Limit  
      Assertion Failed: Error - "exceeds credit not in {  
          "errors": [  
              {  
                  "title": "balance (22100.0000000000) exceeds credit (2300.0000000000)",  
                  "detail": {  
                      "model": "Customer"  
                  },  
                  "code": 2001  
              }  
          ]  
      }  
  
      Captured stdout:  
      one last thing by the way  
  
  
  
Failing scenarios:  
  features/place_order.feature:10  Custom Service: add_order - bad  
  
1 feature passed, 1 failed, 0 skipped  
3 scenarios passed, 1 failed, 0 skipped  
12 steps passed, 1 failed, 0 skipped, 0 undefined  
Took 0m0.036s  