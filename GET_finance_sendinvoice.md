# GET /finance/sendinvoice

запрос на формирование детальной выписки и отправки на почту

* method: `GET`
* path: `/finance/sendinvoice`
* parameters: JSON data {str mail, real amount} (все обязательные)


Пример входных параметров: 

`data:{"mail": "akiskin@1bit.ru","amount": 999}`


Пример ответа:


	{"result" : true}