# Feature: User can sell a cat

## Scenario: User can Upload an Item (Cat image)

```
    As a registered user
    I want to upload a cat images
    Because I want to buy them
    Given I have my image on my computer
    When I sign-in or sign up on the website
    And "Login"
    And click on "Sell"
    Then I'm can upload my images
    And enter a  description
    And click on "Sell"
    And I see "Your images are well for sale." notice
```

## Scenario: User can see the seller profile

```
    As a registered user
    I want to see the seller profile
    Because I want buy his images
    Given I am an authenticate User
    When I go on the home page
    And click on "Image"
    Then I should see more details about Image
    And I can click on "By(user_id)"
    Then I should see all images sell by the sellers
```

# Feature: User-seller see sales history
```
    As a authentified user-seller
    I want see the sales history
    Because I want to see the total revenue
    When I click on "Profile"
    And click on "Sales history"
    Then I see all sales and the User who buy them
    And I see the total revenue.
```
