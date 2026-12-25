# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** Hun Lyhorng
- **Student ID:** e20220188
- **Learner Lab user name:** HUN_LYHORNG
- **Date completed:** 25/12/2026

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions and Answers

### 1. `Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?

DynamoDB accepts these two items because the table uses a **composite primary key**, consisting of a partition key (`Name`) and a sort key (`Color`).

Although both items have the same partition key (`Apple`), their sort key values are different (`Red` and `Green`). Therefore, DynamoDB treats them as two separate items. The combination of both keys must be unique.

### 2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.

The API's GET method uses HTTP GET to receive requests from clients. However, DynamoDB's `GetItem` operation is called through an HTTP POST request.

Therefore, API Gateway translates the client's GET request into a POST request to DynamoDB and specifies the `GetItem` action to retrieve the requested item.

### 3. What does a mapping template do? Use your GET template as the example: where does each value come from?

A mapping template converts the incoming API request parameters into the JSON format expected by the DynamoDB service.

In the GET method:

- `TableName` comes from the predefined table name `Fruits`.
- `Name` comes from the `{name}` path parameter in the API URL, using `$input.params('name')`.
- `Color` comes from the `color` query string parameter, using `$input.params('color')`.

For example, when calling `GET /fruit/Apple?color=Red`, the mapping template converts the request into a DynamoDB `GetItem` request containing the table name `Fruits` and the primary key values `Apple` and `Red`.

### 4. What happened when you called `GET /fruit/Apple` without the `color` parameter? Why?

The API request failed because the required `color` query string parameter was missing.

In the GET method configuration, the `color` parameter was marked as **Required** under Method Request. Since DynamoDB uses both `Name` and `Color` as the composite primary key, the API needs both values to retrieve a specific item.

Therefore, the request must include the color parameter, for example:

`GET /fruit/Apple?color=Red`

### 5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.

**Advantage:** Direct integration reduces infrastructure complexity because there is no need to deploy or maintain an EC2 server or Lambda function. It also reduces the number of services involved in processing API requests.

**Limit:** Direct integration provides less flexibility for custom business logic and complex data processing because requests and responses mainly depend on API Gateway configuration and mapping templates.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.
