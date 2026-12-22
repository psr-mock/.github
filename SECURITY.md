# Security Policy

PSR Mock is in maintenance mode. Its packages receive security fixes and the changes needed to stay compatible with [psr-components](https://github.com/psr-components/psr-components), which replaces them. New code should use psr-components.

## Supported versions

| Version | PHP | Security fixes |
| --- | --- | --- |
| 1.2.x | 8.5 and later | Yes |
| 1.1.x | 8.2 to 8.4 | Yes |
| 1.0.x and earlier | 8.1 | No |

This applies to each package:

- [psr-mock/http](https://github.com/psr-mock/http)
- [psr-mock/http-client-implementation](https://github.com/psr-mock/http-client-implementation)
- [psr-mock/http-factory-implementation](https://github.com/psr-mock/http-factory-implementation)
- [psr-mock/http-message-implementation](https://github.com/psr-mock/http-message-implementation)

1.1.x is the last line that runs on PHP 8.2 to 8.4. On PHP 8.5 or later, use 1.2.x.

## Reporting a vulnerability

Report vulnerabilities privately. Open the **Security** tab of the affected repository and choose **Report a vulnerability**, or use one of these links:

- [Report in psr-mock/http](https://github.com/psr-mock/http/security/advisories/new)
- [Report in psr-mock/http-client-implementation](https://github.com/psr-mock/http-client-implementation/security/advisories/new)
- [Report in psr-mock/http-factory-implementation](https://github.com/psr-mock/http-factory-implementation/security/advisories/new)
- [Report in psr-mock/http-message-implementation](https://github.com/psr-mock/http-message-implementation/security/advisories/new)

Issues and outside pull requests are closed, so please don't report a vulnerability in public.
