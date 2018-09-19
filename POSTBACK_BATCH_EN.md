# BuzzScreen Postback API Guide - Batch Postback
This postback API is only for publishers who are using *Batch* postback. For detail, please contact to Buzzvil BD Manager.

### 1. Request Direction
* BuzzScreen -> Publisher Server
 
### 2. HTTP Request method

* **POST**
 
### 3. HTTP Request URL

* Defined by publisher
 
### 4. HTTP Request Parameters

* Parameters used for batch postback is basically the same as those of [real time postback](POSTBACK_EN.md). But in batch postback, the definition and value of paramters might differ as desribed in this doc. 

* Optional Parameters
    * `data` : This is only included when parameter encryption is enabled.(please refer to 5. HTTP Request Parameter Encryption)

* Info

| Field | Type | Description |
|-------|------|-------------|
| transaction_id | String(64)  | Use this to prevent duplicate rewards payouts.<br>If there exists a record with the same transaction_id in your server, don't give out the rewards to prevent duplicated payment.<br>**The maximum length of transaction_id is 64, so make sure that your system supports it beforehand.** |
| user_id        | String  | User_id defined by publisher |
| event_at       | Long    | The timestamp of the reward event in <br>timestamp value.<br>Time will be in UTC of the date. |
| extra          | String  | the date on which the user data has been collected. The format is 'YYYY-MM-DD HH:mm:ss'. |
| action_type | String | The type of action that the user has done in order to get the point.<br>New types can be added later.<ul><li>d: daily user activity</li></ul>|
| point | Integer | Total reward points to offer for users.<br>Total reward point is calculated based on user's daily activity. 
| data | String  | (Optional) Use this parameter when the parameters are encrypted. Please refer to the below for more information. |

### 5. HTTP Request Parameter Encryption
Guide for decrypting 'data' parameter when HTTP Request Parameter Encryption is enabled. Please follow the process below in order.

1. JSON serialized parameters with UTF-8 encoding
2. AES(CBC mode, PKCS7 padding) encryption
3. base64 encoding

Encrypted data should be sent as 'data' parameter in HTTP POST request.
When receiving it, data parameter from HTTP POST request should be decrypted as below.

1. base64 decoding
2. AES decoding
3. JSON load
 
Please request for AES key and IV value to your account manager.
 
- Example in plaintext
```json
{
    "transaction_id": 429482977, 
    "user_id": "testuserid76301", 
    "event_at": 1442984268,
    "extra": "2018-09-18 00:00:00", 
    "action_type": "d", 
    "point": 2    
}
```

- Example in ciphertext
    
    > AES key and IV value in the example are both '12341234asdfasdf'.

```
ePmd4+b9COUcUg2QZpzxugysNB/6TjE7uMWp1v3go6WO4gtbkotgijn6RPdb79pVkBlhxw2zQu7sWn+BM9+0YFXgVmIrl7nlqFhZQ8/0xDTZN48LNttvSLRnDCHXxeU7Mfucfw8wDa/1/+SbSgn9UoSUzHVDDk40Rt2S5nopQ0xqLedo2wPEQl9wovkhf+JrdD9ltEB9TFw1Uf+hvg8EQIBQp5bQIDlRzafh1hXhGH59vYdjO4TsjjlsX2eUa/v9
```

### 6. HTTP Response Code

BuzzSreen determines the success of the request based on the response code received from the publisher.

* 200(ok): The code when the publisher server processed the request properly.

* Response code other than 200: BuzzScreen retries the request to the publisher server up to 5 times exponentially within 24 hours. (1 minute, 10 minutes, 1 hour, 3 hours, 24 hours)

> **Note that even if the body contains an error, BuzzScreen will not retry if the response code is 200.**