# Playwright Automation Testing – SauceDemo Application

## Project Overview

This project is an automation testing framework developed using **Playwright with JavaScript**. It automates the login, add-to-cart, and checkout functionalities of the SauceDemo web application.

The project follows the **Page Object Model (POM)** design pattern to improve code reusability, maintainability, and readability.

##  Technologies Used

- JavaScript
- Playwright
- Node.js
- Visual Studio Code
- Page Object Model (POM)

##  Application Under Test

Website: https://www.saucedemo.com/

##  Project Structure

```text
Playwright-Automation-Project/
│
├── PageObject/
│   └── LoginPageObject.js
│
├── PageAction/
│   └── LoginPageAction.js
│
├── tests/
│   └── LoginTestScript.spec.js
│
├── playwright.config.js
├── package.json
└── README.md
```

##  Test Scenarios Covered

### 1. Valid Login
- Navigate to SauceDemo application.
- Enter valid username and password.
- Click on the Login button.
- Verify successful navigation to the Products page.

### 2. Locked-Out User Login
- Enter locked-out username and password.
- Click on the Login button.
- Verify that the error message is displayed.

### 3. Add Product to Cart
- Login with valid credentials.
- Add Sauce Labs Backpack to the cart.
- Verify the cart count.
- Open the cart.
- Verify that the product is displayed.

### 4. Checkout Functionality
- Login with valid credentials.
- Add a product to the cart.
- Navigate to the cart.
- Click on Checkout.
- Enter customer details.
- Continue to order overview.
- Finish the order.
- Verify successful order confirmation.

##  Test Credentials

| Username | Password | Description |
|---|---|---|
| standard_user | secret_sauce | Valid user |
| locked_out_user | secret_sauce | Locked-out user |

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
```

### Step 2: Navigate to Project Folder

```bash
cd Playwright-Automation-Project
```

### Step 3: Initialize Node.js (if not already initialized)

```bash
npm init -y
```

### Step 4: Install Playwright

```bash
npm install -D @playwright/test
```

### Step 5: Install Playwright Browsers

```bash
npx playwright install
```

##  Execute Test Cases

Run all test cases:

```bash
npx playwright test
```

Run tests in headed mode:

```bash
npx playwright test --headed
```

Run a specific test file:

```bash
npx playwright test tests/LoginTestScript.spec.js
```

##  View Test Reports

After test execution, generate and open the Playwright HTML report:

```bash
npx playwright show-report
```

## 🏗️Framework Design – Page Object Model

This project uses the Page Object Model (POM) design pattern.

**1. LoginPageObject.js**
- Stores web element locators.
- Maintains locators for login, products, cart, and checkout pages.

**2. LoginPageAction.js**
- Contains reusable methods for performing user actions.
- Handles login, adding products to cart, and checkout operations.

**3. LoginTestScript.spec.js**
- Contains test scenarios.
- Uses Playwright `test` and `expect` methods.
- Validates application functionality.

##  Key Learning Outcomes

- Understanding Playwright automation with JavaScript.
- Implementing the Page Object Model (POM).
- Creating reusable methods.
- Working with XPath locators.
- Handling asynchronous operations using `async` and `await`.
- Performing UI functional testing.
- Validating application behavior using assertions.

## Author

**Sneha**



⭐ If you find this project useful, feel free to star the repository!
