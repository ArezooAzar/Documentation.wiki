
Before start make sure, you have a client credential which is included zeebe and tasklist. 
Save the credentials, later on we will use them 

[how to create client credential ](https://docs.camunda.io/docs/0.25/guides/getting-started/setup-client-connection-credentials/)



***

In order to have an access to GraphQL API, first need to have an token and then send a request to the GraphQL API.

**Generate token**: 

*  Navigate to **cluster--> API--> click on View button** of respective client credentials 
* There is a filed called **OAuth URL** : copy the value of this input field ( its a link that need to send request to get the token) 
* Open postman and send POST request to the link that you copy in last step
* add the following json as body : 

<pre><code> {
"client_id": "client_id",
"client_secret": "client_secret", 
"audience": "tasklist.ultrawombat.com",
"grant_type": "client_credentials" 
}`  </code></pre>

>  Update client id and client secret Id according to your credentials
>  keep  audience and grant_type is it is 

In header add the following value : 
<pre><code>Content -type: application-json</code></pre>

Now send the request and in response you will get the token 

**Get access to the GraphQL API**

Now we have token and ready to send some query in GraphQL 

* Get the tasklist URL ( you can find it under  **cluster--> API--> click on View button ** of respective client credentials  filed Tasklist URL ) 
* Send Post request to the URL that you get in step above
* If you use Postman to send the HTTP request, in Authorisation section select bearer-token and copy and past the token that you got as response from Generate Token section 

you should have an access to the GraphQL API and ready to send any query that you want 









