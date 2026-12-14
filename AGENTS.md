# Mailchimp

Add member to audience creates or updates contacts through the
[Mailchimp Marketing API](https://mailchimp.com/developer/marketing/api/) using the member's
OAuth connection.

## Audience membership

- Resolve the account's datacenter through `https://login.mailchimp.com/oauth2/metadata`.
  An invalid token can return HTTP 200 with an `error` field. Check it before using the endpoint.
- Address members by the MD5 hash of the lowercased email. Use PUT with `status_if_new` set to
  `subscribed` so adding an existing member preserves their opt-out.
