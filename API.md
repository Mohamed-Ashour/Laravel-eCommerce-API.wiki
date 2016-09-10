This is how you can use the API:

- To register a user send request:  
**Post** http://localhost:8000/api/register   
with name, email and password as parameters  

- To login a user send request:  
**Post** http://localhost:8000/api/login
with email and password as parameters  

If the email and password are correct you will receive json web token.  
you should save it to use it in the next requests.

- To get the logged in user details send request:    
**Get** http://localhost:8000/api/authenticate?token={user_web_token}

- To list all products in latest order send request:  
**Get** http://localhost:8000/api/products?token={user_web_token}

- To list all categories send request:  
**Get** http://localhost:8000/api/categories?token={user_web_token}

- To list all products in specific category  send request:  
**Get** http://localhost:8000/api/categories/{category_id}?token={user_web_token}
 