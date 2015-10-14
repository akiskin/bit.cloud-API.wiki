# GET /finance/company/update

запрос на формирование детальной выписки и отправки на почту

* method: `GET`
* path: `/finance/comapny/update`
* parameters: JSON data {str INN, date KPP, date LegalName} (все обязательные)


Пример входных параметров: 

`data:{"INN":"770255643566","KPP":"77020001","LegalName":"ПАО \"Мы внедряем\""}`


Пример ответа:


	{"Result" : true}