# LTI session confinement on expiry, cross-launch, admin accounts and document actions

PR: [workspacecommons/docs-plugin-lti#1](https://github.com/workspacecommons/docs-plugin-lti/pull/1)

## TLDR

A Deep Linking session stays confined after its settings expire, and each launch clears the other launch kind's session key. Staff and superuser accounts never take part in an LTI session. LTI sessions can no longer duplicate a document, and a move must keep the document inside the launched subtree.

## Deep Linking sessions

The settings reader returns nothing for expired or unreadable settings and leaves their session key in place, so the permission class keeps refusing the rest of the API. [Settings reader](https://github.com/zxxma/docs-plugin-lti/blob/be14671b5328b40b79df4d90f90fd8b30ea33eaa/backend/lti/services/deep_link.py#L118-L129) · [Confinement check](https://github.com/zxxma/docs-plugin-lti/blob/be14671b5328b40b79df4d90f90fd8b30ea33eaa/backend/lti/permissions.py#L205-L207)

A resource-link launch removes the Deep Linking key, and a Deep Linking launch removes `lti_context` and the saved launch language. The middleware logs out a session that still holds both keys. [Resource-link launch](https://github.com/zxxma/docs-plugin-lti/blob/be14671b5328b40b79df4d90f90fd8b30ea33eaa/backend/lti/views.py#L210) · [Deep Linking launch](https://github.com/zxxma/docs-plugin-lti/blob/be14671b5328b40b79df4d90f90fd8b30ea33eaa/backend/lti/views.py#L600-L601) · [Middleware](https://github.com/zxxma/docs-plugin-lti/blob/be14671b5328b40b79df4d90f90fd8b30ea33eaa/backend/lti/middleware.py#L71-L92)

## Staff and superuser accounts

Account matching skips staff and superuser accounts, so such a launch falls back to a ghost account. The middleware logs out any LTI or Deep Linking session whose account carries either flag. [Matching](https://github.com/zxxma/docs-plugin-lti/blob/be14671b5328b40b79df4d90f90fd8b30ea33eaa/backend/lti/services/identity.py#L182-L188) · [Middleware](https://github.com/zxxma/docs-plugin-lti/blob/be14671b5328b40b79df4d90f90fd8b30ea33eaa/backend/lti/middleware.py#L84-L90)

## Document actions

`duplicate` joins the document actions an LTI session is refused. A move is allowed only when the moved document is not the launched root, the target lies in the launched subtree, and a move onto the launched root places the document as its child. [Refused actions](https://github.com/zxxma/docs-plugin-lti/blob/be14671b5328b40b79df4d90f90fd8b30ea33eaa/backend/lti/permissions.py#L64-L73) · [Move check](https://github.com/zxxma/docs-plugin-lti/blob/be14671b5328b40b79df4d90f90fd8b30ea33eaa/backend/lti/permissions.py#L233-L259) · [Tests](https://github.com/zxxma/docs-plugin-lti/blob/be14671b5328b40b79df4d90f90fd8b30ea33eaa/backend/lti/tests/test_permissions.py#L849-L908)
