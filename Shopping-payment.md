```
Feature : Payment


  Scenario: User order his cart
    As a Shopper 
    I want to order my cart
    Because I have checked out my cart 
    Given I am a logged-in user
    When I go to the cart page
    And click on "Order”
    Then the stripe interface displays
    And I enter my bank details
    And I click on Payment
    And I see a notice “Your order is confirmed”
```
