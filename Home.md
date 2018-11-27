# CryptoTax

## Useful Links
https://lepture.com/en/2018/structure-of-a-flask-project

https://github.com/hack4impact/flask-base/tree/master/app

https://stackoverflow.com/questions/14415500/common-folder-file-structure-in-flask-app

https://www.patricksoftwareblog.com/structuring-a-flask-project/


## Database

- Users
    - id
    - gov_id
    - first_name
    - last_name
    - password
    - ethereum_id
    - contracts ( <—> Contracts table)

- Admins
    - id
    - first_name
    - last_name
    - password

- Contracts
    - id
    - type
    - description
    - ethereum_addr


## Routes

- register (User, Admin)
- login (User, Admin)
- **API**
    - /users
        - GET (Admin)
        - POST (Admin)

    - /users/<id>
        - GET (User, Admin)
        - DELETE (Admin)
        - UPDATE (User, Admin)

    - /users/<id>/contracts
        - GET (User, Admin)
        - POST (Admin)
        - DELETE (Admin)
        - UPDATE (Admin)

    - /contracts
        - GET (User, Admin)
        - POST (Admin)

    - /contracts/<id>
        - GET (User, Admin)
        - DELETE (Admin)
        - UPDATE (Admin)

