## Context

SMTP Pipelining is a SMTP extension to save round trips when sending mails.

Most of the SMTP servers support Pipelining, it would be good if we support this in vertx-mail-client.

## Considerations

* Checking if SMTP server supports `Pipelining` by identifying `PIPELINING` keyword in the `EHLO` response.
* If SMTP server support `Pipelining`, the client will group the `MAIL FROM` and all `RCPT TO` commands together with the `DATA` into one unit, and the client will send this unit in one call without waiting for a response to each individual command.
* If none of recipients is accepted and server responds `3xx` code for the `DATA` command, client should send a dot `.` then close the mail transaction.
* If none of recipients is accepted and server responds `5xx` code for the `DATA` command, client should just close the mail transaction

## Configurations in vertx-mail-client

* Propose to have a `boolean pipelining` property in `MailConfig` with default value to `true`. Normally as long as the SMTP server supports `Pipelining`, client should just follow this improved approach. But sometimes there  maybe pipelining related bugs in server and/or client, having this property can have an opportunity to switch back to the normal way.

## References
* RFC Spec: https://tools.ietf.org/html/rfc2920
* Issue: https://github.com/vert-x3/vertx-mail-client/issues/143
* Feature branch: https://github.com/gaol/vertx-mail-client/tree/support_pipelining