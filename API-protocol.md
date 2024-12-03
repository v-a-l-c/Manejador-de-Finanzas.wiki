# APIs protocol request and response <br></br>
## request filter protocol
![filter_example_request](https://github.com/user-attachments/assets/54d118ec-5f55-494c-9ba7-abd6b33ff9c3) <br></br>
## response filter protocol
![response_example](https://github.com/user-attachments/assets/faf71cf5-1e4f-4f85-befa-f08c07e59824)
## Debts register 
![register_debt_example](https://github.com/user-attachments/assets/3e0e839d-753f-4f45-b302-c1b0bb6eddef)<br></br>
## All debts returned
![all-debts_example](https://github.com/user-attachments/assets/ce830cdf-9a85-4256-99a0-3df3c2895399)<br></br>
### delete debt and transfer to expenses section
![delete_debt_example](https://github.com/user-attachments/assets/c23136d4-f4bf-4f1a-9e67-fb5c838e371f)<br></br>
### calculate debt interest per month
```json
{
    "message": "server_calc_debts",
    "resource": {
        "1": {
            "amount": "3000.00",
            "creditor": "Rappi",
            "end_of_date": "Sat, 15 Mar 2025 00:00:00 GMT",
            "interest": 0.03,
            "payments": {
                "1": {
                    "calc_amount": 1030.0,
                    "date": "2025-01-15"
                },
                "2": {
                    "calc_amount": 1030.0,
                    "date": "2025-02-15"
                },
                "3": {
                    "calc_amount": 1030.0,
                    "date": "2025-03-15"
                },
                "5": {
                    "total_to_pay": 3090.0
                }
            }
        }
    }
}