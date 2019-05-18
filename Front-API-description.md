
### Список пользователей + рейтинг

[{<br>
"user_id":long,<br>
"username":"string",<br>
"ratio":int},<br>
...<br>
]

### Инфа о пользователе<br>

{<br>
"user_id":long,<br>
"username":"string",<br>
"first_name":"string",<br>
"last_name":"string",<br>
"date_reg":"string(unix timestamp)",<br>
"ratio":int,<br>
achievements:<br>
[{<br>
"id":"string",<br>
"name":"string",<br>
"cost":int<br>,
"date":"string(unix timestamp)",<br>
"icon":"string_url_link"<br>
},<br>
...<br>
]<br>
}<br>

### Инфа об ачивках<br>
{<br>
authors:
[<br>
{<br>
"author_name":"",<br>
"achievements":[<br>
{"id":"string",<br>
"name":"string",<br>
"description":"string",<br>
"cost":int,<br>
"icon":"string_url_link",<br>
"creation_date":"string(unix timestamp)"},
....
]<br>
}<br>
]<br>
}<br>



