<!---
OUTLINE

explain forward secrecy
explain that forgetting things can be hard for a computer (registers, garbage)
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