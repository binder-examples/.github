# Security Policy

## About these repositories

The repositories in the `binder-examples` organization are small example
repositories, provided as-is, to show how to make a repository work with
[Binder](https://mybinder.org). They are not software releases, most are not
actively monitored, and they may pin old versions of their dependencies.
Do not use them as-is in production.

## Reporting a Vulnerability

Private security issues (GHSA) are **not** enabled on the repositories of this
organization. Please do **not** open a public issue for a security problem.

If you find a security vulnerability:

- **In one of these example repositories**, send a report to security@jupyter.org.
- **In Binder itself** (mybinder.org, BinderHub, repo2docker, JupyterHub),
  report it to the relevant project in the
  [jupyterhub organization](https://github.com/jupyterhub), by opening a private
  security issue (GHSA) in that repository, or by sending a report to
  security@jupyter.org.
- **In a dependency used by an example** (a Python or R package, a base image…),
  report it to that project upstream, following its own security policy.

See more information in our [docs](https://jupyter.org/security).
