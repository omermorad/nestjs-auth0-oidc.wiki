To fully understand the examples, you need to have some background about OAuth 2.0 protocol and Open ID Connect.

Before running each of the examples, we need to simulate and run the authorization server itself which also acts as the issuer, for this, we use an npm package called `oidc-provider` (like Auth0 uses in their examples); \
You don't need to worry about it, it is just a replacement of the Auth0 authorization server for example purposes only; In a real-world scenario, you just need to use the example as it is.

Let's start by diving into the most basic example where we implement a basic application with Open ID Connect.

