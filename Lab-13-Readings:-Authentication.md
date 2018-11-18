Readings include:

* https://en.wikipedia.org/wiki/Basic_access_authentication
* https://jwt.io/introduction/
* https://www.owasp.org/index.php/Authentication_Cheat_Sheet

To bookmark include:
* https://www.npmjs.com/package/bcrypt
* https://www.npmjs.com/package/jsonwebtoken


From the Authentication Cheat Sheet: 

> **Authentication** is the process of verification that an individual, entity or website is who it claims to be. Authentication in the context of web applications is commonly performed by submitting a user name or ID and one or more items of private information that only a given user should know.

> **Session Management** is a process by which a server maintains the state of an entity interacting with it. This is required for a server to remember how to react to subsequent requests throughout a transaction. Sessions are maintained on the server by a session identifier which can be passed back and forward between the client and server when transmitting and receiving requests. Sessions should be unique per user and computationally very difficult to predict. 

Basic Auth refers to the process of authenticating users of web properties, to determine that the user is who he or she says he is. 

Although sometimes used interchangeably, _Authentication_ and _Authorization_ are really two separate things. Authorization occurs after authentication, and refers to the process of determining whether the user has privileges to use specific resources on a web application.

For example, John Doe is authenticated as himself on acme.com. This gives him access to some basic routes such as the products search form. John is designated with the role of 'Customer' on acme.com, so the /update-prices route will not be available to him (indeed links to it will not even appear on acme.com when John logs in), as his role is not authorized to update product prices.

Basic Auth uses a user:password combination, which is encoded in a variant of Base64 and appended to the string "Basic " and added to the HTTP authorization header.

To prevent users from continually having to login as they access resources on a website, developers typically supplement Basic Auth with the Bearer Auth strategy. This strategy provides the browser with a token that is submitted as proof of identity when subsequent assets are accessed. These tokens may expire or be replaced instantaneously to limit security risks.

Another advantage of using the Bearer Auth strategy: the database may not need to be accessed to authenticate subsequent requests of the user.

JSON Web Tokens are the best way to implement a token strategy, as JSON is compact and can be digitally signed using public/private keys for security. Because JSON maps directly to objects, JWTs are easier to work with than other protocols that utilize XML.  

To use JWTs, when a user is authenticated, a JWT is generated and returned to the browser. If the user attempts to access a protected route, the token is passed to the auth middleware to be analyzed. The token is concatenated to the "Bearer " string and like Basic, passed along via the authentication header.

Tokens can be generated to carry a payload of useful information, such as user name and role. Although tokens are encoded, they are _not_ encrypted and can effortlessly be decoded on sites such as jwt.io, so care must be taken with how these are implemented.







