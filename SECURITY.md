# Security policy

This repository holds the compose files of Panda's public stacks:
Technitium, the DNS server of the hosts at home, and wol-relay. A weakness in
them can expose the LAN's DNS or let someone wake machines on it.

## Reporting a vulnerability

Please report privately, through GitHub: the repository's **Security** tab,
then **Report a vulnerability**. Do not open a public issue or pull request for
a security problem.

Useful details: the stack and setting concerned, what an attacker can do, and
how to reproduce it against a stack started from this repository.

## Scope

- In scope: the compose files and CI in this repository.
- Out of scope: vulnerabilities in Technitium itself, or in wol-relay's code
  (report those to [PatrickH298/wol-relay](https://github.com/PatrickH298/wol-relay)).
  Updates to both arrive here through Renovate.
