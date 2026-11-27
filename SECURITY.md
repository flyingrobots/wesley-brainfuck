# Security

## Reporting a vulnerability

Email <security@flyingrobots.dev>. Please do not open a public issue for a vulnerability.

Include what you found, how to reproduce it, the commit, and what an attacker could do with it. You will get an acknowledgement, and a fix or a decision will be coordinated with you before anything is made public.

## Supported versions

This is an example program, pre-1.0 and unpublished. Fixes are made on `main` only.

## What it does with its input

It takes no input apart from one optional `--source` flag. The GraphQL schema is built in, it reads no files, uses no network, and starts no processes. The Brainfuck interpreter is bounded: it refuses programs that read input and stops after one million steps.
