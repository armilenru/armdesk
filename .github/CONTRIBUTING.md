# Contributing to ArmDesk

ArmDesk is RustDesk with a thin layer of our own on top, listed in the
README under "What differs from upstream". Most of the code is RustDesk's, so
most fixes belong there.

## Where a change goes

- Something RustDesk does too: a pull request to
  [RustDesk](https://github.com/rustdesk/rustdesk). It reaches ArmDesk with
  the next RustDesk release we merge.
- Something in our layer (the name and icons, the default servers, updates
  from www.armilen.ru, the privacy link, these documents): a pull request
  here.
- A vulnerability: privately, as the [security policy](SECURITY.md)
  describes, never in a pull request.

## A pull request here

- One reason per pull request, as small as it can be.
- The description says why; the diff already shows what.
- A bug fix comes with a test that fails without it.
- The build, the tests and the README check have to pass.
- English or Russian.
