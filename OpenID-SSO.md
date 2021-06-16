Smalltown allows you to use OpenID for SSO.

## Why 
Mastodon currently allows you to set up Single Sign On (SSO) with frameworks including SAML, LDAP, PAM, and CAS. However, it does not support OpenID. OpenID is widely used and makes it easier for users to sign up through popular services like Google and Facebook, or through an organization where they already have an identity, like their local newspaper. This makes life easier for both users and admins.

## How
To set up your site to support SSO with OpenID Connect, you first need to select an OpenID provider. This is the service that will handle authentication. 

Once you have an OpenID provider, edit ```.env.production``` to add the following variables:

```
OIDC_ENABLED=true
OIDC_DISPLAY_NAME=phantauth
OIDC_ISSUER=https://phantauth.net
OIDC_DISCOVERY=true
OIDC_SCOPE=openid,profile,email
OIDC_UID_FIELD=preferred_username
OIDC_CLIENT_ID=test.client
OIDC_CLIENT_SECRET=...
OIDC_REDIRECT_URI=https://example.social/auth/auth/openid_connect/callback
```

* ```OIDC_ENABLED``` is a flag that tells Smalltown you are using OpenID Connect.
* ```OIDC_DISPLAY_NAME``` is the name of the OpenID provider. This will be displayed on login buttons. Restricted to one word.
* ```OIDC_ISSUER``` is the root URL for the authorization server.
* ```OIDC_DISCOVERY``` is a flag that determines whether [OpenID discovery](https://openid.net/specs/openid-connect-discovery-1_0.html) should be used. Recommended if the OpenID provider supports discovery.
* ```OIDC_SCOPE``` specifies which OpenID scopes to include. ```openid```, ```profile```, and ```email``` are recommended for most use cases.
* ```OIDC_UID_FIELD``` specifies the field of the user info response to be used as a username. Defaults to ```sub```.
* ```OIDC_CLIENT_ID``` is the OAuth2 client id obtained from the OpenID provider.
* ```OIDC_CLIENT_SECRET``` is the OAuth2 client secret obtained from the OpenID provider.
* ```OIDC_REDIRECT_URI``` is the URL that the OpenID provider will call after it has finished authorization. Should almost always be ```https://example.social/auth/auth/openid_connect/callback```.

This is typically all that you will need to configure OpenID Connect to work with Smalltown. However, if you have a more complex use-case, or want to learn more, checkout the [official OpenID Connect documentation](https://openid.net/connect/) and/or the [Omniauth OpenID Connect documentation](https://gitlab.com/gitlab-org/gitlab-omniauth-openid-connect).

## Appendix
When successfully configured, a button with ```OIDC_DISPLAY_NAME``` will be added to the log-in and sign-up forms.

![Screen Shot of log-in page with SSO button](https://user-images.githubusercontent.com/25374112/122265265-8703d380-cea6-11eb-871e-9de254b1f3f0.png)

