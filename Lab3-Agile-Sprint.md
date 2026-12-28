# Lab 3: Agile Mock Sprint

## Project

E-commerce website with authentication, product listing, search, shopping cart,
order placement, and order confirmation.

## Agile Roles

- Scrum Master
- Product Owner
- Development Team

## User Stories

| ID | User Story | Acceptance Criteria | Priority | Points |
|---|---|---|---|---:|
| US-1 | As a customer, I want to create an account, so that I can save my preferences. | Valid data creates an account; duplicate email is rejected. | High | 5 |
| US-2 | As a customer, I want to sign in, so that I can access my account. | Valid credentials create a session; invalid credentials show an error. | High | 3 |
| US-3 | As a customer, I want to search for products by name, so that I can find items quickly. | Matching products are shown; no-match result is clear. | High | 5 |
| US-4 | As a customer, I want to add products to a cart, so that I can review purchases. | Cart quantity and total update correctly. | High | 5 |
| US-5 | As a customer, I want to place an order, so that I can complete a purchase. | Valid cart produces an order and confirmation. | High | 8 |
| US-6 | As a registered customer, I want to view order history, so that I can track purchases. | Orders appear with status and date. | Medium | 5 |
| US-7 | As an administrator, I want to add products, so that customers can browse current stock. | Product appears in the listing after valid submission. | Medium | 5 |

## Sprint Goal

Deliver a usable registration, product-search, cart, and order-flow slice.

## Task Breakdown

**US-1: Create an account**

- Design the signup form.
- Implement server-side validation.
- Connect to the database.
- Write signup test cases.
- Test success and invalid input.

**US-3: Search products**

- Add search input.
- Implement search filtering.
- Display no-result message.
- Test matching and empty searches.

**US-4: Add to cart**

- Create cart state.
- Add quantity controls.
- Calculate totals.
- Test cart updates.

**US-5: Place an order**

- Create checkout form.
- Validate the order.
- Save the order.
- Display confirmation.
- Test the complete flow.

## Mock Board

| Backlog | To Do | In Progress | Done |
|---|---|---|---|
| Account history | Signup form | Search implementation | No completed items yet |
| Admin product entry | Cart implementation |  |  |
| Order tracking |  |  |  |

## Sprint Review

- Review the selected user stories.
- Demonstrate the board and completed increments.
- Discuss one challenge and one improvement.

## Sprint Retrospective

- **What went well:** Team members understood priorities and divided work.
- **What could improve:** Refinement and acceptance criteria should be completed earlier.
- **Next action:** Hold a short backlog-refinement meeting before sprint planning.
