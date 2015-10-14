# GET /finance/senddetailedreport

запрос на формирование детальной выписки и отправки на почту

* method: `GET`
* path: `/finance/senddetailedreport`
* parameters: JSON data {str mail, date datefrom, date dateto} (все обязательные)


Пример входных параметров: 

`data:{"mail": "akiskin@1bit.ru","datefrom": ""date": "2015-07-13T00:00:00"","dateto": ""date": "2015-07-30T00:00:00""}`


Пример ответа:


	{"result" : true}