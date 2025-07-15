# 🇬🇧 UK Tax Calculator API

This API allows you to calculate tax details based on a provided gross salary. It returns a breakdown of gross salary, total tax, and net salary.

---

## 🚀 Endpoint

### `POST /api/taxCalculator/calculate`

Calculates the tax based on the provided salary input.

---

### 📥 Request

**Content-Type:** `application/json`

#### Body

```json
{
  "salary": 60000
}
```

- `salary` (integer, required): The annual gross salary in GBP. Must be a positive number greater than 0.

---

### 📤 Response (200 OK)

```json
{
  "grossSalary": 60000,
  "totalTax": 12000,
  "netSalary": 48000
}
```

- `grossSalary`: Echo of input
- `totalTax`: Calculated tax
- `netSalary`: Salary after tax

---

### ⚠️ Error Responses

#### 400 Bad Request

```json
{
  "error": "Salary must be greater than 0."
}
```

Occurs when the salary is missing or invalid (e.g., zero or negative).

---

## 🛠️ Notes

- All calculations are mocked and do not represent actual HMRC rules.
- Update logic inside `UKTaxCalculatorService` for production-grade tax rules.

---

## 📎 Example cURL

```bash
curl -X POST https://yourdomain.com/api/taxCalculator/calculate \
     -H "Content-Type: application/json" \
     -d '{ "salary": 60000 }'
```