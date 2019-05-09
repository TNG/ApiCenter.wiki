Currently ApiCenter can use Atlassian Crowd as an authentication provider, or disregard user authentication entirely (the default) for those who want to try the service without setting up Crowd. In this case, any user can log in with any username, the password field is simply ignored.

In `backend/src/main/resources/application.properties`, this is configured by the line:
```
auth.service=crowd
```
Writing `auth.service=none`, or deleting the line (not specifying an authentication service), will remove user authentication.

#### Atlassian Crowd
To use Atlassian Crowd as an authentication provider, [add ApiCenter
as an external application in Atlassian Crowd](https://confluence.atlassian.com/crowd/adding-an-application-18579591.html#AddinganApplication-add) and configure
the following files within ApiCenter:

- `backend/src/main/resources/crowd.properties`
```
application.name=### Set the name of the application as specified in the Atlassian Crowd Console ###
application.password=### Set the password of the application as specified in the Atlassian Crowd Console ###
crowd.server.url=### Set the URL to the Atlassian Crowd Server service-endpoint, e.g. http://localhost:8095/crowd/services/ ###
```

- `backend/src/main/resources/application.properties`
```
jwt.secret=### Define a secret that is used to sign JWTs ###
```