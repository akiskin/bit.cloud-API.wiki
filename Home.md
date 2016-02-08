#Welcome to the bit.cloud-API wiki!


##Общие сведения об API

HTTP сервис, вход-выход - JSON

Аутентификация - BASIC AUTH

##Методы

### Общие

[ANY /authenticate](ANY_authenticate)

[GET /account/registration](GET_account_registration)

[GET /account/activation](GET_account_activation)

[GET /account/password/restore/{mail}](GET_account_password_restore)

[GET /account/password/set/{code}/{password}](GET_account_password_set)

[GET /account/password/change/{password}](GET_account_password_change)

[GET /applications](GET_applications)

[GET /timezones](GET_timezones)


### Действия с тарифами
[GET /tariffs](GET_tariffs)

[GET /tariffs/{id}](GET_tariffs_id)

[GET /tariffs/{id}/quote](GET_tariffs_id_quote)

[GET /mytariffs](GET_mytariffs)

[GET /mytariffs/{id}/show/{appid}](GET_mytariffs_id_show_appid)

[GET /mytariffs/{id}/add](GET_mytariffs_id_add)

[GET /mytariffs/{id}/{appid}/modify](GET_mytariffs_id_appid_modify)

[GET /mytariffs/{id}/{appid}/stop](GET_mytariffs_id_appid_stop)

### Действия с приложениями абонента

[GET /myapplications](GET_myapplications)

[GET /myapplications/{id}/load](GET_myapplications_id_load)

### Финансовые (денежные) действия

[GET /finance/balance](GET_finance_balance)

[GET /finance/transactions](GET_finance_transactions)

[GET /finance/senddetailedreport](GET_finance_senddetailedreport)

[GET /finance/company](GET_finance_company)

[GET /finance/company/update](GET_finance_company_update)

[GET /finance/sendinvoice](GET_finance_sendinvoice)


### Действия с пользователями (сотрудниками)

[GET /myemployees](GET_myemployees)

[GET /myemployees/{id}/password/change/{password}](GET_myemployees_id_password_change)

[GET /myemployees/{id}/password/restore](GET_myemployees_id_password_restore)

[GET /myemployees/{id}/applicationrights](GET_myemployees_id_applicationrights)

[GET /myemployees/{id}/block](GET_myemployees_id_block)

[GET /myemployees/{id}/unblock](GET_myemployees_id_unblock)

[GET /myemployees/sessions](GET_myemployees_sessions)



### Инфоцентр

[GET /information/news](GET_information_news)

[GET /information/news/{id}](GET_information_news_id)

[GET /information/warnings](GET_information_warnings)