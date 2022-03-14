&nbsp;
&nbsp;
# Feature: Application Integration  
  
&nbsp;
&nbsp;
## Scenario: GET Customer
&emsp;  Scenario: GET Customer  
&emsp;&emsp;    Given Customer Account: ALFKI  
&emsp;&emsp;    When GET Customer API  
&emsp;&emsp;    Then ALFKI retrieved  
<details>
<summary>Tests - _and their logic_ are transparent.. click to see Logic</summary>


```
*** here is the logic for: GET Customer ***
```
</details>
  
&nbsp;
&nbsp;
## Scenario: GET Department
&emsp;  Scenario: GET Department  
&emsp;&emsp;    Given Department TBD  
&emsp;&emsp;    When GET Department with SubDepartments API  
&emsp;&emsp;    Then SubDepartments returned  
<details>
<summary>Tests - *and their logic* are transparent.. click to see Logic</summary>


```
*** here is the logic for: GET Department ***
```
</details>
  
&nbsp;
&nbsp;
# Feature: Place Order  
  
&nbsp;
&nbsp;
## Scenario: Custom Service: add_order - good
&emsp;  Scenario: Custom Service: add_order - good  
&emsp;&emsp;    Given Customer Account: ALFKI  
&emsp;&emsp;    When Good Order Placed  
&emsp;&emsp;    Then Balance Adjusted (demo: chain up)  
&emsp;&emsp;    Then Products Reordered  
<details>
<summary>Tests - *and their logic* are transparent.. click to see Logic</summary>


```
*** here is the logic for: Custom Service: add_order - good ***
```
</details>
  
&nbsp;
&nbsp;
## Scenario: Custom Service: add_order - bad
&emsp;  Scenario: Custom Service: add_order - bad  
&emsp;&emsp;    Given Customer Account: ALFKI  
&emsp;&emsp;    When Order Placed with excessive quantity  
&emsp;&emsp;    Then Rejected per Credit Limit  
&emsp;&emsp;    Then And Test  
<details>
<summary>Tests - *and their logic* are transparent.. click to see Logic</summary>


```
*** here is the logic for: Custom Service: add_order - bad ***
```
</details>
  
2 features passed, 0 failed, 0 skipped  
4 scenarios passed, 0 failed, 0 skipped  
14 steps passed, 0 failed, 0 skipped, 0 undefined  
Took 0m0.061s  