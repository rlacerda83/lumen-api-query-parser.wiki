Add the Query Parser in the controllers you need and simply instantiate passing the Request and the Model.

```php
$queryParser = ParserRequestFactory::createParser($request, $model);
$queryBuilder = $queryParser->parser();
```
The function parser return a instance of QueryBuilder.

Examples
========

Here are a few basic usages.

Assuming you have a model of users and the table has the following fields:
- id,
- Name,
- Status

### Sort:
To make the ordering, you need only send a parameter called sort, and the value should be the field you want to sort.

**Sort asc**:
- Example call - `http://yourapi.com/users?sort=id`
- Result - `Select * from users order by id asc;`

**Sort desc**:
To sort desc need to put the character **-** before the field.

- Example call - `http://yourapi.com/users?sort=-id`
- Result - `Select * from users order by id desc;`

To order multiple fields, you must separate the fields by commas.

**Sort multiple**:
- Example call - `http://yourapi.com/users?sort=id,name`
- Result - `Select * from users order by id, name asc;`

### Filter Example:
To make the filter, you need to send a parameter with the name of the field, and the value should be the value you want to filter.

You can send more than one value per field, separating them with commas.

**Filter simple**:
- Example call - `http://yourapi.com/users?id=2`
- Result - `Select * from users where id = 2;`

**Filter multiple value**:
- Example call - `http://yourapi.com/users?id=1,5`
- Result - `Select * from users where (id = 1 or id = 5);`

**Combined filters**:
- Example call - `http://yourapi.com/users?id=1&name=Alex`
- Result - `Select * from users where id = 1 and name = 'Alex';`

### Limiting columns:
To limit columns, you need only send a parameter called columns, and the value should be the field you want to return.

**Example 1**:
- Example call - `http://yourapi.com/users?columns=id`
- Result - `Select id from users;`

**Example 2**:
- Example call - `http://yourapi.com/users?columns=id,to,from`
- Result - `select id,to,from from users;`

### Working with join:

To access the fields of a join you need to inform the table through the **addTables()** method;

```php
$queryParser = ParserRequestFactory::createParser($request, $model);
$queryParser->addTables(['join_table']);
$queryBuilder = $queryParser->parser();
```

In the query string the table name must come before the field name, separated by **|**.

**Example 1**:
- Example call - `http://yourapi.com/users?id=1&users_address|country=BR`
- Result: 
``` sql
select users.id from users
inner join users_address on users_address.user_id = users.id
where users.id = 1 and users_address.country=BR;
```

[← Installation](https://github.com/rlacerda83/lumen-api-query-parser/wiki/Installation)