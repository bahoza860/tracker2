<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Club Expense Tracker</title>

  <!-- STEP 1: HTML STRUCTURE -->

  <!-- STEP 2: CSS STYLING -->
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: #f4f4f4;
      padding: 20px;
    }

    .container {
      max-width: 1000px;
      margin: auto;
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }

    h1 {
      text-align: center;
      margin-bottom: 20px;
      color: #333;
    }

    .form-group {
      margin-bottom: 15px;
    }

    label {
      display: block;
      margin-bottom: 5px;
      font-weight: bold;
    }

    input, select {
      width: 100%;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }

    button {
      background: #222;
      color: white;
      padding: 10px 15px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }

    button:hover {
      background: black;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 20px;
    }

    table th,
    table td {
      border: 1px solid #ddd;
      padding: 10px;
      text-align: left;
    }

    table th {
      background: #222;
      color: white;
    }

    .total-box {
      margin-top: 20px;
      background: #222;
      color: white;
      padding: 15px;
      border-radius: 5px;
      text-align: center;
      font-size: 20px;
    }

    .delete-btn {
      background: red;
      padding: 6px 10px;
    }

    .delete-btn:hover {
      background: darkred;
    }
  </style>
</head>
<body>

  <div class="container">
    <h1>Club Expense Tracker</h1>

    <!-- Expense Form -->
    <form id="expenseForm">

      <div class="form-group">
        <label>Expense Name</label>
        <input type="text" id="title" required />
      </div>

      <div class="form-group">
        <label>Amount</label>
        <input type="number" id="amount" required />
      </div>

      <div class="form-group">
        <label>Category</label>
        <select id="category">
          <option>Operations</option>
          <option>Events</option>
          <option>Transport</option>
          <option>Food</option>
        </select>
      </div>

      <div class="form-group">
        <label>Paid By</label>
        <input type="text" id="paidBy" required />
      </div>

      <button type="submit">Add Expense</button>
    </form>

    <!-- Total Expenses -->
    <div class="total-box">
      Total Expenses: $<span id="total">0</span>
    </div>

    <!-- Expense Table -->
    <table>
      <thead>
        <tr>
          <th>Name</th>
          <th>Amount</th>
          <th>Category</th>
          <th>Paid By</th>
          <th>Action</th>
        </tr>
      </thead>

      <tbody id="expenseList"></tbody>
    </table>
  </div>


  <!-- STEP 3: JAVASCRIPT -->
  <script>
    const form = document.getElementById('expenseForm');
    const expenseList = document.getElementById('expenseList');
    const totalDisplay = document.getElementById('total');

    let expenses = JSON.parse(localStorage.getItem('expenses')) || [];

    // Save to Local Storage
    function saveExpenses() {
      localStorage.setItem('expenses', JSON.stringify(expenses));
    }

    // Display Expenses
    function displayExpenses() {
      expenseList.innerHTML = '';

      let total = 0;

      expenses.forEach((expense, index) => {
        total += Number(expense.amount);

        const row = document.createElement('tr');

        row.innerHTML = `
          <td>${expense.title}</td>
          <td>$${expense.amount}</td>
          <td>${expense.category}</td>
          <td>${expense.paidBy}</td>
          <td>
            <button class="delete-btn" onclick="deleteExpense(${index})">
              Delete
            </button>
          </td>
        `;

        expenseList.appendChild(row);
      });

      totalDisplay.textContent = total;
    }

    // Add Expense
    form.addEventListener('submit', function(e) {
      e.preventDefault();

      const title = document.getElementById('title').value;
      const amount = document.getElementById('amount').value;
      const category = document.getElementById('category').value;
      const paidBy = document.getElementById('paidBy').value;

      const expense = {
        title,
        amount,
        category,
        paidBy
      };

      expenses.push(expense);

      saveExpenses();
      displayExpenses();

      form.reset();
    });

    // Delete Expense
    function deleteExpense(index) {
      expenses.splice(index, 1);
      saveExpenses();
      displayExpenses();
    }

    // Initial Load
    displayExpenses();
  </script>

</body>
</html>
