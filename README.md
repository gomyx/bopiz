# bopiz logintoken(1)

logintoken.py creates and checks signed login tokens: JSON Web Tokens (JWT) signed with HMAC.

## NAME

logintoken.py - sign and verify HS256, HS384 and HS512 tokens

## SYNOPSIS

    logintoken.py sign   [--sub ID] [--aud NAME] [--ttl 15m] [--claims JSON]
    logintoken.py verify TOKEN|- [--aud NAME] [--leeway SECONDS]

Both forms accept `--alg` and `--key-env`.

## DESCRIPTION

The signing key is read from an environment variable, `TOKEN_SECRET` unless you name another. It is never taken from the command line. A key shorter than the hash output is refused: 32 bytes for HS256, 48 for HS384, 64 for HS512.

`sign` prints a token. It always sets `iat` and `exp`, replacing any values of those names in `--claims`.

`verify` prints the claims as JSON only if every check passes:

- the header algorithm equals `--alg`, so `none` and swapped algorithms are refused
- the signature matches, compared in constant time
- `exp`, if present, is in the future and `nbf`, if present, has passed
- `aud` matches `--aud`; a token carrying an audience is refused if you give none

## OPTIONS

    --claims JSON     object of claims to sign (default {})
    --sub ID          subject, usually the user id
    --aud NAME        audience to set, or to require
    --ttl N[smhd]     lifetime for sign (default 1h)
    --leeway SECONDS  tolerated clock difference for verify
    --alg NAME        HS256 (default), HS384, HS512
    --key-env VAR     variable holding the key

## EXIT STATUS

0 on success. 1 when a token is rejected, the key is too short or the claims are not a JSON object. 2 for command-line usage errors.

## EXAMPLE

With a throwaway key exported as `TOKEN_SECRET`:

```
$ python3 logintoken.py sign --sub user42 --claims "$(cat claims.json)" --ttl 15m
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyb2xlIjoiZWRpdG9yIiwiYXBwIjoie3tOQU1FfX0iLCJpYXQiOjE3OTgwMjQ2NzksImV4cCI6MTc5ODAyNTU3OSwic3ViIjoidXNlcjQyIn0.3Uh03U8xYFbzdALYAsX8LOwqXt3cKADvRnz8nimy3Cs
```

Passing that token to `verify` gives:

```
{"app": "bopiz", "exp": 1798025579, "iat": 1798024679, "role": "editor", "sub": "user42"}
```

Adding one character to its end gives `rejected: bad signature`.

## USE FROM PYTHON

The two core functions can be imported; the key is passed as bytes and a failed check raises `TokenError`.

```python
from logintoken import sign, verify, TokenError
token = sign({"sub": "user42", "exp": 2000000000}, key)
claims = verify(token, key, alg="HS256", leeway=30)
```

Unlike the command, the imported `sign` adds no timestamps and does not check the key length, so set `exp` yourself and use a long random key.

## SECURITY NOTES

The payload is encoded, not encrypted. Anyone holding a token can read it, so put no passwords or private data in claims.

A token given as an argument is visible in the process list and shell history. Use `verify -` and pipe it in on a shared machine.

## LIMITS

There is no revocation list: a stolen token works until it expires. Public-key algorithms (RS256, ES256, EdDSA) are not supported. `verify` accepts a correctly signed token that has no `exp` claim, which matters if something else signs with the same key.
