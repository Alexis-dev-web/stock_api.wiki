
* Get User
    ### Endpoint
    ```
        "GET": "/apiv1/user"
    ```
    
    ### Headers
    ```
        "Authorization": "token-user-auth"
    ```

    ### Params 
    ``` 
        "user_id": "uuid"
    ```

    ### Response
        1.- Successful 
            code: 200,
            response: 
                "data": {
                     "created_at": "detetime",
                     "email": "string",
                     "gender": "enum", //MALE, FEMALE
                     "id": "STRING",
                     "last_name": "STRING",
                     "name": "string",
                     "updated_at": "datetime"
                }
        2.- Failure (Bad Request) 
            "code": 400, 
            "example": {
                "message": "Error message"
            }
        3- Failure (Authentication)
            "code": 401,
            "example": {
                "message": "Authentication expired"
            }

