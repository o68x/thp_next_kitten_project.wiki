# Feature: Exchanges between User and Seller

## Scenario: User can ask question about Image

```
    As a registered user
    I want to ask the seller a question
    Because I know more about the Image
    Given I am on the Image show
    When I click in the comment location
    And ask a question
    And click on "Send my question"
    Then the notification "Your has been sent"
```

## Scenario: Seller can answer questions

```
    As a registered seller
    I want see the user questions
    Because I want respond them
    Given I am an authenticate seller
    When I go on the profile page
    And click on "Sales Images"
    Then I should see the Images
    And I can see the users questions on each Image
    Then I should respond of each question
    When I click on "Answer"
    Then I see a notification "Your answer has been sent"
```