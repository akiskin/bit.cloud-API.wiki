# GET /finance/balance
получить описание доступных приложений
* method: `get`
* path: `/finance/balance`
* parameters: none

RecommendedPaymentDate и RecommendedPaymentDate всегда будут иметь нулевые часы-минуты-секунды


Пример ответа:


	{
	"Balance": -30434.87,
	"Grace_maxduration": 1,
	"Grace_lastday": "2015-10-22T00:00:00",
	"Grace_start": "2015-10-07T20:50:33",
	"Overdraft": 700,
	"NextWriteoffDate": "2015-10-31T00:00:00",
	"RecommendedPaymentDate": "2015-11-30T00:00:00",
	"RecommendedPaymentAmount": 45652
	}