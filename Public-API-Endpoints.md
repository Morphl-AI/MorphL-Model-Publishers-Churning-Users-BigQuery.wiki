Welcome to the MorphL API wiki for Predicting Churning Users for Publishers (Google Analytics 360 & BigQuery)!

Below you can find the documentation for authenticating and retrieving predictions from the API endpoints.

All API paths described below are relative to your API domain name (ex. `mydomain.api.morphl.io`).

### 1) Authenticating 

```POST /authorize```

During the [MorphL Orchestrator](https://github.com/Morphl-AI/MorphL-Orchestrator) setup, a random API key and API secret are generated. These can be retrieved from your Orchestrator instance, from the `/home/airflow/.morphl_secrets.sh` file:

```
export MORPHL_API_KEY=pk_*******************
export MORPHL_API_SECRET=sk_*******************
```

Once you have retrieved the API key & secret, you can make a request to authenticate. In case of success, the API will return a **JSON response containing  a JWT (JSON Web Token)** that will be used for authorizing requests to other API endpoints.

| Params | Headers | Success | Error |
| --- | --- | --- | --- |
| `api_key` & `api_secret` | - | `{token:***}` | `{error:"Error message"}`

Sample request using Postman:

![](https://storage.googleapis.com/morphl-docs-community-edition/model-publishers-churning-users-bq/api-authorize.png)

### 2) Retrieving Predictions 

Once a JWT has been retrieved using the `/authorize` endpoint, you can make requests to API endpoints that are responsible for returning predictions. If an invalid JWT is used, the endpoints will return an error with a `401 Unauthorized` HTTP status code.

#### Single Prediction Based on Client ID

```GET /churning-bq/getprediction/<client_id>```

| Headers | Success | Error |
| --- | --- | --- |
| `Authorization:<token>` | `{prediction:`<br/>`  {client_id: <client_id>, prediction: < probability>},`<br/>`status: 1}` | `{status:0, error:"Error message"}`

In the above table:
- **<client_id>** is the Google Analytics Client ID (ex. `GAxxxx.xxxx` format);
- **&lt;token&gt;** is the JWT returned by the `/authorize` endpoint;
- **&lt;probability&gt;** is a floating point number between 0 and 1 that represents the probability that the respective Client ID will churn. 

Sample request using Postman:

![](https://storage.googleapis.com/morphl-docs-community-edition/model-publishers-churning-users-bq/get-prediction.jpg)