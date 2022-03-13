Welcome to the TDD wiki!

Test Results
<pre>
(venv) val@Vals-MacBook-Pro-16 behave % behave           
Feature: Application Integration # features/api.feature:1

  Scenario: GET Customer          # features/api.feature:3
    Given Customer Account: ALFKI # features/steps/api.py:7 0.000s
    When GET Customer API         # features/steps/api.py:11 0.025s
    Then ALFKI retrieved          # features/steps/api.py:23 0.000s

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
</pre>