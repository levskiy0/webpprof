# Security policy

## Supported versions

webpprof is pre-v1. Security fixes are released for the latest minor version of
each module. Upgrade to the latest release before reporting a problem.

## Reporting a vulnerability

Please do not open a public issue for a security problem. Report it privately
through [GitHub private vulnerability reporting](https://github.com/levskiy0/webpprof/security/advisories/new).

Include the affected module and version, a description of the impact, and steps
or code to reproduce it. You should receive a response within seven days. Once
a fix is available, the advisory is published with credit to the reporter
unless you ask otherwise.

## Scope

webpprof records application data such as SQL, request bodies, headers, mail,
and stack traces. Reports about the following are especially welcome:

- Access to captured data without a valid token.
- Redaction bypasses for sensitive keys.
- Cross-site scripting or request forgery in the dashboard.
- The MCP server reaching non-local profilers without `--allow-remote`, or
  exposing payloads without `include_payloads`.

Running the dashboard on a public network without a token, or with
`WithUnsafeUnauthenticatedAccess`, is documented as unsafe and is not a
vulnerability. See [Deployment and data security](docs/security.md).
