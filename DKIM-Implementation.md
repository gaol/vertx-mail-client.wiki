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
* As long as `enableDKIM` is `true` and `DKIMOptions` contains correct configurations like valid private key, sdid, selector etc, the created `MailClient` will generate the `DKIM-Signature` email header for each `MailClient.sendMail` call.

## How to test it
* TODO

## References:
* Issue: https://github.com/vert-x3/vertx-mail-client/issues/102
* DKIM RFC: https://tools.ietf.org/html/rfc6376
