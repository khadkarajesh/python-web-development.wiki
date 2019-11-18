1. Install flask in a virtual environment

``` python
pip install flask
```

2. Install Flask-RestFul 

``` python
pip install flask-restful
```

3. Write the first program in Flask as
``` python

from flask import Flask

app = Flask(__name__)

if __name__ == '__main__':
    app.run(debug=True)

```
Now you can run your first applications in flask on localhost at port 5000 : 
``` python
http://127.0.0.1:5000/ 
```
4. Wait you have a few more things to do:
Import Api and Resources from flask_restful as:
``` python
from flask_restful import Api, Resource

```
5. Initialize the API with the application as:
``` python
api = Api(app, prefix='/v1')

```
6. Create the first resource class to create the first endpoint:
``` python
class HelloWorldResource(Resource):
    @classmethod
    def get(cls):
        return 'Congratulations you have successfully built the first API in the flask'
```
7. add resources on API as:
``` python
api.add_resource(HelloWorldResource, '')
```
Finally, Run the application you will get your API on the following URL:
``` python
http://127.0.0.1:5000/v1
```

--------

Our final code will be:
``` python
from flask import Flask
from flask_restful import Api, Resource

app = Flask(__name__)
api = Api(app, prefix='/v1')


class HelloWorldResource(Resource):
    @classmethod
    def get(cls):
        return 'Congratulations you have successfully built first api in flask'


api.add_resource(HelloWorldResource, '')

if __name__ == '__main__':
    app.run(debug=True)


```

[Github](https://github.com/khadkarajesh/python-web-development/commit/6e05dab1d76810a7ac781d94e12d228d033b8c64)


