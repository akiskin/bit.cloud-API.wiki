# GET /finance/transactions

получить историю финансовых операций

* method: `get`
* path: `/finance/transactions`
* parameters: date `login` (optional), date `name` (optional)

Дата должна быть в JSON нотации, с нулевыми часами-минутами-секундами (пример: 2015-10-31T00:00:00)


Возвращается структура с полями баланса на начало периода (startingbalance), на конец периода (endingbalance) и массив с операциями за период (transactions).

Пример ответа:


	{
	"startingbalance": {
	"date": "2015-07-13T00:00:00",
	"amount": 100
	},
	"endingbalance": {
	"date": "2015-10-13T23:59:59",
	"amount": -10
	},
	"transactions": [
	{
	"id": "sdg7sg7g7g7fs7gs",
	"type": "Акт",
	"date": "2015-07-13T00:00:01",
	"description": "Списание за месяц",
	"startingamount": 100,
	"accrual": 0,
	"wtiteoff": 200,
	"endingamount": -100
	},
	{
	"id": "sdg7sg7g7g7fs7gs",
	"type": "Оплата",
	"date": "2015-07-13T00:00:02",
	"description": "Оплата б/н",
	"startingamount": -100,
	"accrual": 90,
	"wtiteoff": 0,
	"endingamount": -10
	}
	]
	}