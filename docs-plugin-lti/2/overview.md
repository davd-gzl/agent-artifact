# Python 3.12 imports and activation checks

PR: [workspacecommons/docs-plugin-lti#2](https://github.com/workspacecommons/docs-plugin-lti/pull/2)

## TLDR

The backend imports again on Python 3.12 and 3.13, which the project declares it supports. Activation refuses an inactive user or an inactive activity link, and launch input of an unexpected type or character set takes the ordinary path instead of failing.

## Python 3.12 syntax

Seven `except` clauses naming several exceptions now wrap them in parentheses. The bare comma form parses only from Python 3.14, per [PEP 758](https://peps.python.org/pep-0758/), while [`pyproject.toml`](https://github.com/zxxma/docs-plugin-lti/blob/9e364c0e608c80a5bb8d2a41502de727c5485283/backend/pyproject.toml#L19) asks for Python 3.12 or later. [Permission checks](https://github.com/zxxma/docs-plugin-lti/blob/9e364c0e608c80a5bb8d2a41502de727c5485283/backend/lti/permissions.py#L211) · [Activity service](https://github.com/zxxma/docs-plugin-lti/blob/9e364c0e608c80a5bb8d2a41502de727c5485283/backend/lti/services/activity.py#L102) · [Activation view](https://github.com/zxxma/docs-plugin-lti/blob/9e364c0e608c80a5bb8d2a41502de727c5485283/backend/lti/views.py#L685)

## Activation and active flags

An activity link records which Docs document an LMS activity opens. A launch consumes only pending links still marked active. Activation re-checks that the account is active, then locks any existing link for the activity and refuses to re-point it when an administrator switched it off. Two tests cover the deactivated account and the inactive link. [Pending lookup](https://github.com/zxxma/docs-plugin-lti/blob/9e364c0e608c80a5bb8d2a41502de727c5485283/backend/lti/services/activity.py#L209-L220) · [Rights check](https://github.com/zxxma/docs-plugin-lti/blob/9e364c0e608c80a5bb8d2a41502de727c5485283/backend/lti/services/activity.py#L321-L328) · [Locked write](https://github.com/zxxma/docs-plugin-lti/blob/9e364c0e608c80a5bb8d2a41502de727c5485283/backend/lti/services/activity.py#L357-L384) · [Tests](https://github.com/zxxma/docs-plugin-lti/blob/9e364c0e608c80a5bb8d2a41502de727c5485283/backend/lti/tests/test_activation.py#L292-L331)

## Launch input edge cases

The language lookup returns no language when the LMS sends a presentation claim that is not an object or a locale that is not text. Ghost accounts, the stand-in users created for LMS users with no matched Docs account, derive their identifier from UTF-8 bytes, so a non-ASCII LMS identifier hashes without error. Deep Linking uses the shared ghost test, which accepts an account whose `sub` is empty or null. [Locale claim](https://github.com/zxxma/docs-plugin-lti/blob/9e364c0e608c80a5bb8d2a41502de727c5485283/backend/lti/views.py#L142-L143) · [Locale type check](https://github.com/zxxma/docs-plugin-lti/blob/9e364c0e608c80a5bb8d2a41502de727c5485283/backend/lti/services/locale.py#L21) · [Ghost identifier](https://github.com/zxxma/docs-plugin-lti/blob/9e364c0e608c80a5bb8d2a41502de727c5485283/backend/lti/services/identity.py#L56-L60) · [Shared ghost test](https://github.com/zxxma/docs-plugin-lti/blob/9e364c0e608c80a5bb8d2a41502de727c5485283/backend/lti/services/identity.py#L123)
