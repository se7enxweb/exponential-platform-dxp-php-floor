# se7enxweb/exponential-platform-dxp-php-floor

A Composer metapackage that lets the Exponential Platform DXP 4.6 projects (the DXP 4.6 skeletons and
Exponential Platform Legacy 4.6) install on every PHP version they declare, from PHP 7.4 on, with Composer's
security blocking on. It holds no code.

Some fixed releases exist only for part of that PHP range. Each version of this package requires what one PHP
range needs, and Composer installs the one that fits the running PHP:

| Version | PHP | Requires | Why |
|---|---|---|---|
| 1.0.0 | 7.4 | `se7enxweb/graphql-php ~14.11.11` | `ibexa/graphql` 4.6 accepts `overblog/graphql-bundle` 0.14 or 1.6+. On PHP 7.4 only 0.14 installs, and it needs `webonyx/graphql-php` 14, which upstream no longer fixes. se7enxweb/graphql-php 14.11.11 replaces it with the 2026 fixes backported (CVE-2026-40476 and the parser recursion and validation cost advisories). |
| 1.0.1 | 7.4 | `se7enxweb/graphql-php ~14.11.12`, `se7enxweb/flysystem ^2.5.1` | As 1.0.0, with the 16 denial-of-service advisories of December 2026 (fixed upstream in 15.43.1 to 15.53.2) backported to the 14.11 line in se7enxweb/graphql-php 14.11.12. `se7enxweb/exponential-platform-dxp-core` 4.6 accepts `league/flysystem` 2.5.1 (the se7enxweb/flysystem backport of CVE-2026-102601) or 3.36 and later; 3.36 needs PHP 8.0.2, so on PHP 7.4 the project takes se7enxweb/flysystem. |
| 1.1.0 | 8.0 and later | nothing | `overblog/graphql-bundle` 1.6+ and the fixed `webonyx/graphql-php` 15 install there. |

A project requires `"se7enxweb/exponential-platform-dxp-php-floor": "^1.0"`. Because the fork replaces
`webonyx/graphql-php` at its own version, Packagist reports the upstream advisories against it: the project lists
their ids under `config.policy.advisories.ignore-id` (Composer 2.10+) and `config.audit.ignore`, each with the
reason that the fork carries the fix.

License: GPL-2.0-or-later.
