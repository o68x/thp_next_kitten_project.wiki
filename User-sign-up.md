### Feature : Sign up

```
  Scenario: Visitor sign up
    As a visitor
    I want to sign up
    Because I want to become a user and be able to order
    Given I am not registered user
    When I go on sign-up page
    And click on "Sign-up"
    And enter my email, my password, confirm my password
    And click on "Sign up"
    Then I should receive an email confirming my registration
    And I see “You’re now registered user, and email has been sent to you”
```
