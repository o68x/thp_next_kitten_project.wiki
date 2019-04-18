# Feature: User session login

## Scenario: User login with password

```
    As a registered user
    I want to log in
    Because I want to access content
    Given I know my username/password
    When I go on sign-in page
    And enter my username and password
    And click on "Login"
    Then I'm logged in
    And I see "You are now logged in." notice
```

## Scenario: User login forgotten password

```
    As a registered user
    I want to log in
    Because I want to access content
    Given I forgot my username/password
    When I go on sign-in page
    And click on "Forgot password"
    And enter my email
    And click on "Yes I have forgotten my password"
    Then I should receive an email with a link to reset my password
```

# Feature: User session logout
```
    As a authentified user
    I want to log out
    Because I will do something else
    When I click on "Log out"
    Then my session should end
    And I see "You are now logged out." notice
	And I should be redirected to the home page
```
