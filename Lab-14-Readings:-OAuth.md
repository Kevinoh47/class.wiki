Readings include:

* https://aaronparecki.com/oauth-2-simplified/
* https://developers.google.com/identity/protocols/OAuth2
* https://developers.google.com/identity/protocols/OAuth2WebServer
* https://developers.google.com/identity/protocols/OpenIDConnect
* https://en.wikipedia.org/wiki/OAuth

OAuth is a strategy for enabling third parties to request access to a user's account, and represent that user, thus enabling "single click sign on." There are two main parts to OAuth: first, obtaining an access token; second, using the token to make requests on behalf of the user.

OAuth1 is not a suitable solution for native apps, mobile apps, or devices such as game consoles. OAuth 2 provides a better experience for these types of apps.

OAuth1 also does not scale well, whereas OAuth2 does. Also improving on OAuth1, OAuth2 supports the separation of the steps of obtaining user authorization, and handling API calls.

OAuth1 was also more confusing to implement because it required ebcrypting the signing requests, which was difficult. OAuth2 bypasses this complexity by relying on HTTPS for all communication between browsers, clients, and the API. OAuth2 is the current defacto standard.  Google uses OAuth2. With OAuth2, users can share data with an application, but keep user names, passwords, or other information private.

Access tokens should be be sent via the authorization header rather than as part of the URI string for security reasons. (URIs can end up in unsecured log files, for instance.)




