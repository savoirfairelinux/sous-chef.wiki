- [ ] CM Step 0 = Issue 244 : Create meal defaults for a client
  - [ ] Show client meal default for the week on client view
  - [ ] enter qty, size for 7 days of a week, for main dish and side
    dishes
  - [ ] Tasks
    - [X] **Feature/save default meal PR #211 (@maximest-pierre merged July 12)**
- [ ] CM Step 1a = Issue 224 : Get all orders for a given day
  - [ ] Contents
    - See issue 224 picture 1
    - Date for the filter and button to apply filter
    - Button at top of form to allow to automatically create many
      orders ahead of time for ongoing clients for the future date
      specified
    - List of orders (for ongoing or episodic clients) to be
      delivered on the date chosen in the filter
      - Order id, Client name, Order price
      - Button on each line allow to see order detail (form in
        Issue 239)
    - Button to add a new single order for an episodic client (by
      calling form in Issue 239)
  - [ ] Rules
    - See Issue 224 initial comment
    - See Issue 224 pictures 2, and 3
    - To create order(s), use meal defaults previously created (see
      issue 244)
  - [ ] Tasks
    - [X] **Methods to create orders for a given date PR #249 (@lamontfr merged July 14th)**
- [ ] CM Step 1b = Issue 239 : Add an order creation form (Create
  order / Order detail)
  - [ ] Contents
    - The client's name and delivery date of the order
      - the size of the main dish
      - All order items
        - for each, the total and free quantity, the calculated price
      - The total price
    - Button to delete the order
    - Button to save changes
    - Button to cancel
  - [ ] Rules
    - Use meal defaults previously created (see issue 244)
    - Allows to change order item quantities as specified by the
      client who phoned in
    - Manually create one order for a specific client for a given date
    - Calculate price of order based on Roulant rules
    - See Issue 244 initial comment
- [ ] CM Step 2 = Issue 241 : Enter ingredients for the day
  - [ ] Contents
    - See Issue 241 initial comment and picture 1
  - [ ] Rules
- [ ] CM Step 3 = Issue 4 : Generate kitchen count display and print
  - [ ] Tasks
    - [ ] **Refactor view, improve template layout (@lamontfr in progress)**