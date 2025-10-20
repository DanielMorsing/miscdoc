<!---
OUTLINE

opening paragraph about new feature.

explain zeroize as common security practice and why it's flawed except for under forward secrecy
explain forward secrecy
explain that forgetting things can be hard for a computer (registers, garbage)

suggestion from filippo:
you might want to use the Akamai OpenSSL “arena” from the Heartbleed days and the Cloudflare Heartbleed challenge as examples
https://www.techdirt.com/2014/04/14/akamai-admits-its-heartbleed-patch-was-faulty-has-to-reissue-all-ssl-certs-keys/
https://blog.cloudflare.com/the-results-of-the-cloudflare-challenge/

show example with core dump maybe??
Lobby for unified solution (this is the section where I bitch about the C solutions being inadequate)

introduce runtime/secret, explain API
TODO: if we have crypto/tls, x/crypto/ssh integration, tell that people can turn it on via a GODEBUG
and show how they are implemented

explain that in ideal world, the OS state and application state is separate
Show that the OS will occasionally write application state back into us, without us asking
Signal handling, how we manage it
Stack spills from non-go code
vdso stack spills.

Acknowledgements:
Keith Randall for initial implementation
Geomys/filippo for sponsoring and lobbying for a unified solution
--->