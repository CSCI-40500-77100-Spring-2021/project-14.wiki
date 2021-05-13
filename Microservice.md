# Microservice

Our microservice can be used by users from anywhere and through any computer or operating system from the following link:

https://protected-dawn-84514.herokuapp.com/

## Design
![Design diagram](https://i.ibb.co/z7HrL2h/Cam-Scanner-05-12-2021-23-39n-1.jpg)
* When the link is accessed, the microservice will return "/home" page route via .get method.
* Next if you press the "Register" button, you will be taken to the "/register" page. There you can sign-up in our application database by providing your email and password. Once signed up, you can view our "landing" page via "/landing" route.
* If you are already signed up, you can press the "Login" button that will take you to "/login" page. There you can enter your email and password that are saved in the database. It will then take you to "/landing" page. If you enter wrong password, you will be taken to the "/errorPage"

**Diagram:**                 

## REST API:
`.get` API calls were used to render the pages to users where `.post` API calls were used for user data input in "register" and "login" pages
The service can be accessed from [here](https://protected-dawn-84514.herokuapp.com/)
## Characteristics of the microservice:
1. **Self-contained**: This service has no dependancies.
1. **Lightweight**: The microservice works via mongoDB Atlas and heroku cloud HTTP protocols. It has very low overhead and is way less than 1GB
1. **Implementation-independent**: Can be implemented using other programming languages as well. Runs in any technology.
1. **Independently deployable**: It's process is completely independent from our other services or database. It runs in its own database and RESTapis.
1. **Business-oriented**: In our main application, this microservice can be used as the method for the user to login to their own dashboard/profile from where they can lend or rent new cars or preview their history.

### No data consistency mechanisms were needed.

### Services are called synchronously.
