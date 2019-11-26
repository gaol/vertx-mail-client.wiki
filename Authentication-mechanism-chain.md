In SMTP AUTH Extension specification: https://tools.ietf.org/html/rfc4954#page-6:

>   If an AUTH command fails, the client MAY proceed without
>   authentication.  Alternatively, the client MAY try another
>   authentication mechanism or present different credentials by issuing
>   another AUTH

We can try to switch to next authentication mechanism in the preference allowed lists if current one failed. The first succeeded auth method can act as the preferred one in current `MailConfig`. If none of those auth methods succeed, it fails the authentication.

## Considerations

### Preferred order of the authentication mechanisms

The supported authentication mechanisms(also called auth method in this client) by vertx-mail-client are(in security order):
   * XOAUTH2
   * DIGEST-MD5
   * CRAM-SHA256
   * CRAM-SHA1
   * CRAM-MD5
   * LOGIN
   * PLAIN

Users can specify required auth methods by `MailConfig.setAuthMethods()`, anything unknown/unsupported in the specified list are just ignored. Empty authentication mechanisms means it accepts all SMTP server's auth capabilities.

The real authentication mechanisms for a specific SMTP server are the intersection between the above list and the SMTP server's auth capabilities after `EHLO` response.

### Remember successful authentication mechanism

The first successful authentication mechanism in the list should act as default in next call for the same SMTP server.

If the default one failed afterwards, the mail client should try again from the first one in the preference allowed list.

### Fail the authentication if all failed

When all authentication methods failed, the whole authentication process failed. Any authentication succeeded, the whole authentication process succeeds, and it goes to next phase to send the mail.

* Issue: https://github.com/vert-x3/vertx-mail-client/issues/124
* Work branch: https://github.com/gaol/vertx-mail-client/tree/authentications-chain