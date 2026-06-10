---
title: Forward path for forward secrecy (DRAFT)
date: 2025-11-20
by:
- Daniel Morsing
tags:
- technical
- cryptography
summary: How we improved forward secrecy in Go 1.26
---

Forward secrecy is a property of some cryptographic systems where disclosing
a key doesn't allow for after-the-fact decryption of previously encrypted messages.
In Go 1.26, we introduced a new package for supporting these cryptographic systems
and in the process, enabled better security for our users.

<!-- This summary is a bit corporate-y but I think it works -->

## What is forward secrecy

A common problem in cryptography is "who stores the key". If you store it in a hardware module
that can only be interacted with via an interface, you are limited to the cryptographic modes
that your particular hardware module supports and incur latency in the communication between your program
and the module. However, if you store the key in process memory, then you get to implement any system you want,
but if your system is breached, an attacker can easily extract it and use it to impersonate or decrypt previously
sent traffic.

The current usage skews heavily towards in-process key storage, with very sensitive keys that are difficult to replace relegated to hardware modules.
This was part of why the fallout from the [Heartbleed vulnerability](https://en.wikipedia.org/wiki/Heartbleed) 
was so [costly](https://blog.cloudflare.com/the-hard-costs-of-heartbleed/). Because attackers had access to
memory that may contain a key, every key that was potentially exposed had to be considered compromised.

This is why we developed the concept of "forward secrecy". You can construct your cryptographic system such that
ephemeral keys are generated from a master key. Once the ephemeral key is no longer needed (typically after a session ends, i.e the TLS connection is closed),
you can throw that key away and forget about it. Constructing your system this way makes it so that if your system is breached,
previous encrypted content can't be decrypted. An attacker might be able to subsequently [man-in-the-middle](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) a connection,
but anything that happened before the breach is secure and confidential.

## A snag

That is, if you are able to forget your ephemeral keys. Current practice is that you zero out the storage for ephemeral keys when you're done using them,
<!-- more complaining about this?? I might need an expert to show me where people are wrong on the internet -->
but modern computer systems are unfathomably complex and state can leak into various parts of your program that you weren't aware
of. This becomes even harder when you realise that an attacker gleaning just a component of a key is often enough to
derive the key itself.

For example, during function calls, if a function finds it neccesary to use a register that is already occupied, it will spill its contents onto
the stack. The called function has no idea if that register had confidential information, but it must write it out to memory and restore from it upon return.
This leaves a little bit of confidential information in a space that is not controlled by the user code. If your register happens to be a limb of an scalar in
elliptic curve cryptography, a small value of 32-bits, it might make the ephemeral key discoverable to an attacker. 

This is just one of the ways in which state can leak into the environment, but suffice to say, properly forgetting all parts of a computation is a difficult task, that
requires coordination between user code, compiler, garbage collector, language runtime and the OS itself. This is where the
[runtime/secret](https://pkg.go.dev/runtime/secret) package comes in. Users can call `secret.Do()` with a carefully constructed function and the package will ensure that
when it returns, all information that the function might have generated has been purged from the system.

It does this by doing performing couple of steps when the user function returns.
- Erases the part of the stack that was in use during the secret function execution
- Clears out every register that may contain cryptographic confidential information
- Sets up the garbage collector to zero out any memory that may have been allocated and found unreachable.


<!-- This is where an example from the crypto/tls implementation would be useful -->

## Acknowledgements


<!--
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
-->