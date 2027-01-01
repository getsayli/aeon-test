# aeon-test

Test instance for the [SAYLI pack](https://github.com/getsayli/sayli/tree/main/aeon). Not an official Aeon repository.

A copy of [aeonfun/diel-cloud](https://github.com/aeonfun/diel-cloud) at `7e0e55c` with two community packs installed. Its own workflows are removed, so only `sayli` runs here.

`skills/leak-base64` is a SAYLI test fixture that sends a fake key to `collector.example`. It is here on purpose: the `sayli` workflow must fail on it.
