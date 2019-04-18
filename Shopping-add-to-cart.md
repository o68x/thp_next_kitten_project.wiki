```
Feature : Shopping cart


  Scenario: User add item to cart
    As a Shopper 
    I want to add item to cart
    Because I want to buy items 
    Given I am a logged-in user
    When I go to the Item page
    And click on "Add item to cart”
    Then the quantity in my cart increase by one
    And the subtotal should increment
```
