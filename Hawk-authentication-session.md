## What is Hawk and when do I need it?

Hawk is an authentication mecanism famous because of it replay attack protection.

It is a way to prevent users to temper the request content or to replay the same request multiple times.

This is especially useful in games where you don't want users to publish fake scores or if you call costly API's (send SMS, trigger a costly lambda job, etc)

## Hawk credentials management

### How do I retrieve my Hawk credentials?

The credentials should never be transmitted in clear through the network.
In order for this to happen we use the `Hawk-Session-Token` header.

The `Hawk-Session-Token` is a random string of 32 bytes rendered as hexadecimal characters:

    Hawk-Session-Token: 47d5616e561443e79d0db605771db46234a984629a6e681059b76657f790583b

You can retrieve this string if the `account` and the `hawk` plugins are enabled by calling the `POST /accounts/(user_id)/hawk-sessions` endpoint:

    $ http POST https://kinto.dev.mozaws.net/v1/accounts/userID/hawk-sessions -v
    POST /v1/accounts/userID/hawk-sessions HTTP/1.1
    Host: kinto.dev.mozaws.net
    
    
    HTTP/1.1 201 Created
    Hawk-Session-Token: 47d5616e561443e79d0db605771db46234a984629a6e681059b76657f790583b

### How do I remove all of my Hawk credentials?

You can remove all current sessions to your account by calling  `DELETE /accounts/(user_id)/hawk-sessions`

    $ http DELETE https://kinto.dev.mozaws.net/v1/accounts/userID/hawk-sessions -v
    DELETE /v1/accounts/userID/hawk-sessions HTTP/1.1
    Host: kinto.dev.mozaws.net


    HTTP/1.1 204 No Content

## How do I use the Hawk-Session-ID to authenticate with Hawk?

In order to get the hawk credentials to use on the client you will need to:

1. Do an HKDF derivation on the given Hawk-Session-ID. You’ll need to use the following parameters:

        key_material = HKDF(hawk_session, "", 'identity.mozilla.com/picl/v1/sessionToken', 32*2)

2. The key material you’ll get out of the HKDF need to be separated into two parts, the first 32 hex characters are the Hawk ID, and the next 32 ones are the Hawk key.

   Credentials:

        credentials = {
            'id': keyMaterial[0:32]
            'key': keyMaterial[32:64]
            'algorithm': 'sha256'
        }

If you are writing a client, you might find these resources useful:

- With javascript: https://mxr.mozilla.org/mozilla-central/source/services/fxaccounts/FxAccountsClient.jsm#309 & https://github.com/mozilla/gecko-projects/blob/elm/browser/components/loop/content/shared/libs/token.js#L55-L77
- With python: https://github.com/mozilla-services/loop-server/blob/master/loadtests/loadtest.py#L99-L122
