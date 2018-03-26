[Full guide to implement OAth2](https://www.zoho.com/mail/help/api/using-oauth-2.html)

## OAuth 2.0 Overview
In OAuth 2.0, the user can authorize a third-party application to use Zoho Mail resources related to that particular user in a secure manner. 

Step 1: A user wants to use a third-party application/ integration to access or automate Zoho Mail. 

Step 2: The third party app connects with Zoho Mail and requests a token on behalf of the user using this API.

Step 3: Zoho Mail provides a temporary token and a secret code to the third-party app. The secret code is to prevent any forgery and for the server to identify the application from which the requests come in. 

Step 4: The app redirects the user to Zoho Mail along with the temporary token and the secret code. In Zoho Mail, the user sees a prompt to Authorize the third-party app to access his account and data. 

Step 5: The user authorizes the third party app. At this point, the third party app provides the temporary token along with the secret code and gets a permanent Access Token using [this](https://www.zoho.com/mail/help/api/using-oauth-2.html#alink3) API. 

Step 6: All the future actions of the user through the app will be done via the Access Token and the Secret code. 

## Third-Party app - Get Client ID and Client Secret:
You need to register the app with the Zoho Developer console to get the Client ID and Client Secret.  To register your application, follow the instructions below: 

* Access the Zoho Developer Console at https://accounts.zoho.com/developerconsole.
* In API Credentials page, click on Add Client ID to create a new Client ID and Client Secret. 
* Provide the Client Name, Client Domain and the Authorized redirect URIs. (The redirect URI is the callback entry point of the app and is different from the entry point of the app.)
* You will get a set of OAuth 2.0 details with the Client ID and Client Secret shared only between Zoho and the application.