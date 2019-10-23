# Introduction

> DomainKeys Identified Mail (DKIM) permits a person, role, or
   organization that owns the signing domain to claim some
   responsibility for a message by associating the domain with the
   message.

> DKIM separates the question of the identity
   of the Signer of the message from the purported author of the
   message.

**DomainKeys Identified Mail (DKIM) Signatures** normally provides a way to test that the email comes from the identity(person or organization) as the email claims itself by signing and verifying the selected email headers and body. A message can contain multiple signatures.

There are 2 main actions, one is the the **email singing**, another is the **email verification**. Both of them can work in Mail User Agent(MUA), which is `vertx-mail-client` in this case.

Email Signing and Verification uses public-key cryptography. It signs the email using the secret private-key, and provides a key in the email header so that the recipients can query the DNS about the associated public-key by querying the specified DNS TXT record.

## Email Signing
The information needed to sign the email:
* The private key
* The signing algorithm
* The selected email headers to sign
* The email body
* The domain site where the public key can be found
* The selector used to query the public key

## Email Verification
* As a SMTP client, there is no email signature verification in `vertx-mail-client`

## Proposed Implementation in vertx-mail-client

As a SMTP client, `vertx-mail-client` will provide a way to sign the email. The signing process should be performed indirectly as long as user specify sufficient information.

So, the proposed changes in `vertx-mail-client` are:
* Introduce DKIM configuration to `MailConfig`, called: `DKIMOptions` and `enableDKIM`
* As long as `enableDKIM` is `true` and `DKIMOptions` contains correct configurations like valid private key, sdid, selector etc, the created `MailClient`s will generate the `DKIM-Signature` email header for each `MailClient.sendMail` call.

## Email with large attachment
* Now `vertx-mail-client` supports ReadStream for the attachment which may be a large one.
* To calculate the body hash, the stream will be going through twice.
   * If the ReadStream is a AsyncFile, we may going through again
   * If the content is small, we may cache it in memory for second going through
   * If the ReadStream is a non-reset type like a http response or something, it should be good to provide a way to redirect the ReadStream to current local, then delete it after calculation, but this has risks of information leaks in case of deletion failure.

## How to test it
* Add [james-dkim](https://james.apache.org/jdkim/main/index.html) as test scope dependency for the test.

## References:
* Issue: https://github.com/vert-x3/vertx-mail-client/issues/102
* DKIM RFC: https://tools.ietf.org/html/rfc6376
