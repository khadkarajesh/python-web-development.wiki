# List of Users 
``` python
users = [{
    'name': 'Bob',
    'address': 'USA',
    'profession': 'software engineer'
},
    {
        'name': 'Jhon',
        'address': 'Australia',
        'profession': 'Architect'
    },
    {
        'name': 'Martin',
        'address': 'Canada',
        'profession': 'Singer'
    }
]


class UserResource(Resource):
    @classmethod
    def get(cls):
        return users


api.add_resource(UserResource, '/users')

```
Endpoint
``` python
{{url}}/v1/users
```
HTTP Verb
``` python
GET
```

# Create User
``` python
from flask_restful import request

class UserResource(Resource):
    @classmethod
    def post(cls):
        user = request.get_json()
        users.append(user)
        return user
```
Endpoint 
``` python
{{url}}/v1/users
```

HTTP Verb
``` python
POST
```

Body
``` python
 {
        "name": "Mark",
        "address": "USA",
        "profession": "Engineer"
 }
```
Headers:
``` python
Content-Type:application/json
```
# Update User
``` python
from flask_restful import request

class UserResource(Resource):
    @classmethod
    def put(cls):
        data = request.get_json()
        name = data['name']
        for user in users:
            if user['name'] == name:
                users.remove(user)
                users.append(data)
        return data
```
Endpoint 
``` python
{{url}}/v1/users
```

HTTP Verb
``` python
PUT
```

Body
``` python
 {
        "name": "Mark",
        "address": "Germany",
        "profession": "Developer"
 }
```
Headers:
``` python
Content-Type:application/json
```
# Delete User
``` python
from flask_restful import request

class UserResource(Resource):
     @classmethod
    def delete(cls):
        name = request.get_json()['name']
        for user in users:
            if user['name'] == name:
                users.remove(user)
                return {}, 204
        return {"message": F"User with {name} doesnt exit"}, 400
```

Endpoint 
``` python
{{url}}/v1/users
```

HTTP Verb
``` python
DELETE
```

Body
``` python
 {
        "name": "Mark",
 }
```
Headers:
``` python
Content-Type:application/json
```

----
# Final Code
``` python

from flask import Flask
from flask_restful import Api, Resource, request

app = Flask(__name__)
api = Api(app, prefix='/v1')


class HelloWorldResource(Resource):
    @classmethod
    def get(cls):
        return 'Congratulations you have successfully built first api in flask'


users = [{
    'name': 'Bob',
    'address': 'USA',
    'profession': 'software engineer'
},
    {
        'name': 'Jhon',
        'address': 'Australia',
        'profession': 'Architect'
    },
    {
        'name': 'Martin',
        'address': 'Canada',
        'profession': 'Singer'
    }
]


class UserResource(Resource):
    @classmethod
    def get(cls):
        return users

    @classmethod
    def post(cls):
        user = request.get_json()
        users.append(user)
        return user

    @classmethod
    def put(cls):
        data = request.get_json()
        name = data['name']
        for user in users:
            if user['name'] == name:
                users.remove(user)
                users.append(data)
        return data

    @classmethod
    def delete(cls):
        name = request.get_json()['name']
        for user in users:
            if user['name'] == name:
                users.remove(user)
                return {}, 204
        return {"message": F"User with {name} doesnt exit"}, 400


api.add_resource(UserResource, '/users')
api.add_resource(HelloWorldResource, '')

if __name__ == '__main__':
    app.run(debug=True)

```

[Github](https://github.com/khadkarajesh/python-web-development/commit/79acfbfadcc503969566839a6f5fb349d7c3197a#diff-6e38f16215ae91c11fc5c54b74c66d54)
