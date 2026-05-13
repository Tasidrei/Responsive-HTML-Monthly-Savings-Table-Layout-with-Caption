<!DOCTYPE html>
<html>
<head>
  <style>
    table {
      width: 100%;
      max-width: 600px;
      border-collapse: collapse;
      margin: 20px auto;
    }

    caption {
      font-weight: bold;
      margin-bottom: 10px;
    }

    th, td {
      border: 1px solid black;
      padding: 8px;
      text-align: left;
    }

    th {
      background-color: #f2f2f2;
    }

    /* RESPONSIVE PART */
    @media (max-width: 600px) {
      table, thead, tbody, th, td, tr {
        display: block;
      }

      tr {
        margin-bottom: 15px;
      }

      th {
        background-color: #ddd;
      }

      td {
        text-align: right;
        padding-left: 50%;
        position: relative;
      }

      td::before {
        content: attr(data-label);
        position: absolute;
        left: 10px;
        text-align: left;
        font-weight: bold;
      }
    }
  </style>
</head>
<body>

  <table>
    <caption>Monthly savings</caption>
    <thead>
      <tr>
        <th>Month</th>
        <th>Savings</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td data-label="Month">January</td>
        <td data-label="Savings">$100</td>
      </tr>
      <tr>
        <td data-label="Month">February</td>
        <td data-label="Savings">$50</td>
      </tr>
      <tr>
        <td data-label="Month">March</td>
        <td data-label="Savings">$300</td>
      </tr>
      <tr>
        <td data-label="Month">April</td>
        <td data-label="Savings">$250</td>
      </tr>
      <tr>
        <td data-label="Month">May</td>
        <td data-label="Savings">$50</td>
      </tr>
      <tr>
        <td data-label="Month">June</td>
        <td data-label="Savings">$125</td>
      </tr>
      <tr>
        <td data-label="Month">July</td>
        <td data-label="Savings">$100</td>
      </tr>
      <tr>
        <td data-label="Month">August</td>
        <td data-label="Savings">$50</td>
      </tr>
      <tr>
        <td data-label="Month">September</td>
        <td data-label="Savings">$500</td>
      </tr>
      <tr>
        <td data-label="Month">October</td>
        <td data-label="Savings">$100</td>
      </tr>
      <tr>
        <td data-label="Month">November</td>
        <td data-label="Savings">$50</td>
      </tr>
      <tr>
        <td data-label="Month">December</td>
        <td data-label="Savings">$100</td>
      </tr>
    </tbody>
  </table>

</body>
</html>
