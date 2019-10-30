# Introduction

> DomainKeys Identified Mail (DKIM) permits a person, role, or
   organization that owns the signing domain to claim some
   responsibility for a message by associating the domain with the
   message.

> DKIM separates the question of the identity
   of the Signer of the message from the purported author of the
   message.

**DomainKeys Identified Mail (DKIM) Signatures** normally provides a way to make sure that the email comes from the identity(person or organization) as the email claims itself by signing and verifying the selected email headers and body.

A message can contain multiple signatures.

There are 2 main actions, one is the the **email singing**, another is the **email verification**. Both of them can work in Mail User Agent(MUA), which is `vertx-mail-client` in this case.

Email Signing and Verification uses public-key cryptography. It signs the email using the RSA private-key, and provides a key(called selector) in the email header so that the recipients side can query(usually via DNS) about the associated public-key, and verifies the email using that public-key.

## Email Signing
The information needed to sign the email:
* The RSA private key
* The signing algorithm, defaults to `rsa-sha256`
* The selected email headers to sign
* The email body
* The domain site where the public key can be found, also called Singing Domain Identifier(SDID).
* The selector used to query the public key

## Email Verification
* As a SMTP client, there is no email signature verification in `vertx-mail-client`

## Proposed Implementation in `vertx-mail-client`:

As a SMTP client, `vertx-mail-client` will provide a way to sign the email. The signing process should be performed transparently as long as user specifies sufficient information.

So, the proposed changes in `vertx-mail-client` are:
* Introduce DKIM configuration to `MailConfig`, called: `DKIMSignOptions` and `enableDKIM`
* As long as `enableDKIM` is `true` and `DKIMSignOptions` contains correct configurations like valid private key, sdid, selector etc, the created `MailClient`s will generate the `DKIM-Signature` email header for each `MailClient.sendMail` call.
   * Creates such DKIM enabled `MailClient` can share the `java.security.Signature` instance which has private key initialized.
   * It also benefits that the MailClient creation will fail-fast if there are something wrong in the configurations.

## Email with large attachment
* Now `vertx-mail-client` supports `ReadStream` for the attachment which may be large.
* To calculate the body hash, it will go through the attachment stream before sending it(which will go through again).
   * If the content is small, we may cache it in memory. which should be the default.
   * If the ReadStream is large(defined by user's perspective), it will redirect the attachment's ReadStream to a local temporary file, then delete it after email gets sent.

## How to test it
* [james-dkim](https://james.apache.org/jdkim/main/index.html) is a DKIM implementation in Apache James project, it provides a way to verify the email's DKIM signature.
* This feature implementation will add it as test scope dependency for the test.

## References:
* Issue: https://github.com/vert-x3/vertx-mail-client/issues/102
* Feature branch: https://github.com/gaol/vertx-mail-client/tree/dkim-implementation
* DKIM RFC: https://tools.ietf.org/html/rfc6376
