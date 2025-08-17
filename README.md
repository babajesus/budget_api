# Budget Tracker API 🚀

A simple REST API for budget tracking without any frontend interface.

## 🌐 Live API
Deploy this to get a shareable link like: `https://yourapp.herokuapp.com`

## 📡 API Endpoints

### GET Endpoints
- `GET /` - API documentation
- `GET /balance` - Get current balance
- `GET /transactions` - Get all transactions

### POST Endpoints
- `POST /income` - Add income
- `POST /expense` - Add expense

### DELETE Endpoints
- `DELETE /clear` - Clear all data

## 📋 Usage Examples

### Get Balance
```bash
curl https://yourapp.herokuapp.com/balance
```

### Add Income
```bash
curl -X POST https://yourapp.herokuapp.com/income \
  -H "Content-Type: application/json" \
  -d '{"amount": 1000, "description": "Salary"}'
```

### Add Expense
```bash
curl -X POST https://yourapp.herokuapp.com/expense \
  -H "Content-Type: application/json" \
  -d '{"amount": 200, "description": "Groceries"}'
```

### Get All Transactions
```bash
curl https://yourapp.herokuapp.com/transactions
```

### Clear All Data
```bash
curl -X DELETE https://yourapp.herokuapp.com/clear
```

## 🚀 Deploy to Heroku

1. Install Heroku CLI
2. Login: `heroku login`
3. Create app: `heroku create your-budget-api`
4. Deploy: `git push heroku main`
5. Open: `heroku open`

## 🔧 Local Testing

```bash
python budget_api.py
# API runs on http://localhost:5000
```

## 📊 Response Format

All responses are in JSON format:

```json
{
  "balance": 800.0,
  "success": true,
  "message": "Income of $1000.00 added"
}
```
