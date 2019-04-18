### Feature: Logout

```
  Scenario: User Logout
    As a registered user
    I want to logout
    Because I want to disconnect 
    Given I am already logged in
    When I go on “my account” button
    And click on "Logout"
    Then I'm logged out
    And I see "You are now logged out." notice
```