Smalltown allows admins to configure SSO with Facebook, Google, Twitter, and OpenID.

## Why 
Mastodon allows admins to set up Single Sign On (SSO) with frameworks including SAML, LDAP, PAM, and CAS. However, it does not support SSO through major platforms like Facebook, Google, and Twitter, or with the [OpenID](https://openid.net/connect/) framework. Most people have an identity with Facebook, Google, or Twitter—allowing SSO through them makes life easier for both users and admins. Similarly, OpenID is widely used by organizations large and small—supporting OpenID  makes it easier for users to sign up through through an organization where they already have an identity, like their local newspaper.

## How

* [Facebook](#facebook)
* [Google](#google)
* [Twitter](#twitter)
* [OpenID](#openid)

### Facebook

To set up your site to support SSO with Facebook, you first need to create an app on the [Facebook Developer Platform](https://developers.facebook.com). The redirect uri will be: ```https://example.social/auth/auth/facebook/callback```

Next, edit ```.env.production``` to add the following variables:

```
FACEBOOK_ENABLED=true
FACEBOOK_APP_ID=example_id
FACEBOOK_APP_SECRET=example_secret
```

* `FACEBOOK_ENABLED` is a flag that tells Smalltown you are using Facebook SSO.
* `FACEBOOK_APP_ID` is the app ID that Facebook generates when you create an app on the Facebook Developer Platform.
* `FACEBOOK_APP_SECRET` is the secret key Facebook generates when you create an app on the Facebook Developer Platform.

### Google

To set up your site to support SSO with Google, you first need to create a project with OAuth credentials on the [Google Cloud Platform](https://console.cloud.google.com). The redirect uri will be: ```https://example.social/auth/auth/google_oauth2/callback```

Next, edit ```.env.production``` to add the following variables:

```
GOOGLE_ENABLED=true
GOOGLE_CLIENT_ID=example_id
GOOGLE_CLIENT_SECRET=example_secret
```

* `GOOGLE_ENABLED` is a flag that tells Smalltown you are using Google SSO.
* `GOOGLE_CLIENT_ID` is the client ID that Google generates when you create a project with OAuth credentials on the Google Cloud Platform.
* `GOOGLE_CLIENT_SECRET` is the client secret Google generates when you create a project with OAuth credentials on the Google Cloud Platform.

### Twitter

To set up your site to support SSO with Twitter, you first need to create a project with OAuth enabled and email access on the [Twitter Developer Platform](https://developer.twitter.com/en). The redirect uri will be: ```https://example.social/auth/auth/twitter/callback```

Next, edit ```.env.production``` to add the following variables:

```
TWITTER_ENABLED=true
TWITTER_API_KEY=example_key
TWITTER_API_SECRET=example_secret
```

* `TWITTER_ENABLED` is a flag that tells Smalltown you are using Twitter SSO.
* `TWITTER_API_KEY` is the API key that Twitter generates when you create a project with OAuth enabled on the Twitter Developer Platform.
* `TWITTER_API_SECRET` is the API secret Twitter generates when you create a project with OAuth enabled on the Twitter Developer Platform.

### OpenID
To set up your site to support SSO with OpenID Connect, you first need to select an OpenID provider. This is the service that will handle authentication. 

Once you have an OpenID provider, edit ```.env.production``` to add the following variables:

```
OIDC_ENABLED=true
OIDC_DISPLAY_NAME=phantauth
OIDC_ISSUER=https://phantauth.net
OIDC_DISCOVERY=true
OIDC_SCOPE=openid,profile,email
OIDC_UID_FIELD=unique_id
OIDC_CLIENT_ID=test.client
OIDC_CLIENT_SECRET=...
OIDC_REDIRECT_URI=https://example.social/auth/auth/openid_connect/callback
```

* ```OIDC_ENABLED``` is a flag that tells Smalltown you are using OpenID Connect.
* ```OIDC_DISPLAY_NAME``` is the name of the OpenID provider. This will be displayed on login buttons. Restricted to one word.
* ```OIDC_ISSUER``` is the root URL for the authorization server.
* ```OIDC_DISCOVERY``` is a flag that determines whether [OpenID discovery](https://openid.net/specs/openid-connect-discovery-1_0.html) should be used. Recommended if the OpenID provider supports discovery.
* ```OIDC_SCOPE``` specifies which OpenID scopes to include. ```openid```, ```profile```, and ```email``` are recommended for most use cases.
* ```OIDC_UID_FIELD``` specifies the field of the user info response to be used as a unique id. Defaults to ```sub```.
* ```OIDC_CLIENT_ID``` is the OAuth2 client id obtained from the OpenID provider.
* ```OIDC_CLIENT_SECRET``` is the OAuth2 client secret obtained from the OpenID provider.
* ```OIDC_REDIRECT_URI``` is the URL that the OpenID provider will call after it has finished authorization. Should almost always be ```https://example.social/auth/auth/openid_connect/callback```.

This is typically all that you will need to configure OpenID Connect to work with Smalltown. However, if you have a more complex use-case, or want to learn more, checkout the [official OpenID Connect documentation](https://openid.net/connect/) and/or the [Omniauth OpenID Connect documentation](https://gitlab.com/gitlab-org/gitlab-omniauth-openid-connect).

## Appendix
When successfully configured, a button will be added to the login and sign-up forms.

![Screen Shot of log-in page with SSO button](https://user-images.githubusercontent.com/25374112/122265265-8703d380-cea6-11eb-871e-9de254b1f3f0.png)

