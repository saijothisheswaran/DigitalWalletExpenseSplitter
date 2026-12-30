# 💰 Digital Wallet Expense Splitter

A simple full-stack web application that helps users manage group expenses, split bills among participants, and calculate who owes whom. The application uses Python Flask for the backend and a local CSV file for storing expense records.

## 🚀 Project Overview

The **Digital Wallet Expense Splitter** is designed to make group expense management easier. Users can add expenses, view transaction history, calculate individual shares, and identify how much each participant owes.

This project uses a CSV file as a lightweight local storage system instead of a traditional database.

## ✨ Features

- **Dashboard:** View total expenses, transaction count, and average expense.
- **Add Expense:** Add new expenses with details such as name, amount, payer, participants, date, and category.
- **Expense History:** View previously added expenses in a table.
- **Expense Splitting:** Calculate the equal share for each participant.
- **Who Owes Whom:** Calculate the amount participants need to pay.
- **CSV Storage:** Store expense records locally in a CSV file.
- **Responsive UI:** User-friendly interface for desktop and mobile screens.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML | Web page structure |
| CSS | Styling and responsive design |
| JavaScript | Frontend functionality |
| Python | Backend programming |
| Flask | Web framework and REST APIs |
| CSV | Local data storage |

## 📂 Project Structure

```text
DigitalWalletExpenseSplitter/
│
├── app.py
├── expenses.csv
├── requirements.txt
├── README.md
├── .gitignore
│
├── templates/
│   └── index.html
│
└── static/
    ├── style.css
    └── script.js
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/DigitalWalletExpenseSplitter.git
```

### 2. Navigate to the Project Folder

```bash
cd DigitalWalletExpenseSplitter
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

For Windows PowerShell:

```powershell
venv\Scripts\Activate.ps1
```

### 5. Install Required Packages

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
python app.py
```

### 7. Open in Browser

Visit:

```text
http://127.0.0.1:5000
```

## 🔄 Application Workflow

1. The user opens the Digital Wallet Expense Splitter application.
2. The dashboard displays expense summary information.
3. The user enters a new expense with the required details.
4. JavaScript sends the expense data to the Flask backend using a REST API.
5. Flask validates the data and stores it in the CSV file.
6. The frontend retrieves the expense records and updates the expense history.
7. The backend calculates each participant's share and the amount they owe.

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/expenses` | Retrieve all expenses |
| POST | `/api/expenses` | Add a new expense |
| GET | `/api/expenses/<expense_id>/split` | Calculate expense split |
| GET | `/api/expenses/<expense_id>/owes` | Calculate who owes whom |

## 💡 Example

Consider a group of three friends: Manoj, Arun, and Kumar.

They spend ₹1,200 on dinner, and Manoj pays the full amount.

**Total Expense:** ₹1,200

**Number of Participants:** 3

**Share Per Person:** ₹400

| Participant | Amount |
|---|---:|
| Manoj | Receives ₹800 |
| Arun | Owes ₹400 |
| Kumar | Owes ₹400 |

The application calculates the individual shares and payment details.

## 💾 Data Storage

This project uses a local CSV file named `expenses.csv` to store expense information.

The CSV file contains the following fields:

```text
id, expense_name, amount, paid_by,
participants, date, category
```

New expense records are appended to the CSV file whenever a user adds an expense.

**Note:** The CSV file is used instead of MySQL or another database.

## 📌 Requirements

- Python 3.x
- Flask
- Visual Studio Code
- Web browser (Google Chrome / Microsoft Edge)

## 🔮 Future Enhancements

- User registration and login.
- Individual user dashboards.
- Unequal expense splitting.
- Monthly expense reports.
- Export expense reports as PDF.
- Integration with a real database.

## 👨‍💻 Author

**Sai Jothish E**

## 📄 License

This project is developed for educational and academic purposes.

## Link

https://digitalwalletexpensesplitter-2.onrender.com
