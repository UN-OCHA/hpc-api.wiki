This page provides guidance for authenticating with <https://api.hpc.tools/>.

## Anonymous Access

It is not necessary to authenticate with the HPC API to interact with it,
as there are many API endpoints that you can use to access public data.

Authentication only becomes necessary if you:

* Need to increase your rate limiting
  *(please contact us if this is the case)*
* Access non-public (e.g. unpublished) information
* Modify information on HPC

Take a look at our [guides](Home#guides) for examples of how to use our API to
access public data.

## Authenticating as a person (via Humanitarian ID)

The primary method for authenticating with the HPC api is via
[Humanitarian ID](https://auth.humanitarian.id/) (HID).
Anyone can create an HID user account,
and then authenticate with the HPC API as themselves.

If you have used any of the HPC.tools graphical applications
(such as RPM or Projects Module), then you will have already used an HID account
to log-in to that application.

To authenticate with HID, you need to generate a **Token**
(our applications do this automatically using OAuth),
and then send that token along with all API requests as a `Bearer` token using
the `Authorization` HTTP header:

```
GET / HTTP/1.1
Host: api.hpc.tools
Content-Type: application/json
Authorization: Bearer 8ec8c0bea8ec8c0bea8ec8c0bea8ec8c0bea8ec8
```

### Generating Long-Term HID Tokens

If you would like to have a long-term (non-expiring) token that you can use to
authenticate as a person with HID, you can generate such a token from the HID
documentation page by following the following steps:

1. Visit the official HID documentation page: <https://api.humanitarian.id/docs/>

1. Change the server selector to "Production server."

   ![](images/authentication/001-select-server.png)

   *(this will allow you to make API requests to HID directly from this page)*

1. Expand the "**POST** `/jsonwebtoken` " section:

   ![](images/authentication/002-expand-section.png)

1. Click "Try it out"

   ![](images/authentication/003-try-it-out.png)

1. Enter your Humanitarian ID username & password in the textbox, making sure to
   keep the JSON format presented to you. (1)

   **IMPORTANT: ONLY EVER ENTER YOUR HUMANITARIAN ID USERNAME AND PASSWORD IN
   OFFICIAL WEBPAGES AT `https://api.humanitarian.id` or
   `https://auth.humanitarian.id`**

   Then Click "Execute" (2)

   ![](images/authentication/004-enter-creds.png)

1. Under "Responses", scroll to the bottom of "Response body" and copy the
   token. Make sure that you select everything between the quote marks (`"`)

   ![](images/authentication/005-copy.png)

You can then send this token in the `Authorization` header with any requests as
described above.

**IMPORTANT: DO NOT SHARE THIS TOKEN WITH ANYONE, TREAT IT AS A PASSWORD**

## Authenticating as a system / bot / service

The HPC API also has mechanisms to support authenticating as a service,
which allows for integrations with 3rd party services or dashboards etc...

There is currently no self-service mechanism for registering a service account
with the HPC system, but if you have a need for this we can work out a solution
for you.

Please contact <api-support@hpc.tools> if you need to authenticate as a service.
