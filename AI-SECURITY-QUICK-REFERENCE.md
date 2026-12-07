# Secure AI systems: quick reference

## Managed identity and secrets

A managed identity gives an Azure resource an identity in Microsoft Entra ID. Code running on that resource can request a short-lived access token for the identity; Azure manages the credentials, so the app does not need a long-lived key in its code or configuration.

Use a managed identity when the target service supports Microsoft Entra authentication. If a service still requires a secret, keep it in a secret store such as Azure Key Vault and retrieve it securely at runtime rather than saving it in source code or a committed configuration file.

## RBAC: identity, role, and scope

Azure role-based access control (RBAC) grants permissions through a role assignment with three parts:

- **Identity:** the user, group, application, or managed identity receiving access.
- **Role:** the allowed operations, such as reading blobs or writing blobs.
- **Scope:** the resources where those permissions apply, such as one resource, resource group, or subscription.

Choose a role that permits only the required operations and assign it at the narrowest practical scope. A managed identity proves which app is asking; RBAC determines what that app may do.

## Example: assistant and document indexer

- Give the assistant's managed identity a blob data reader role on the document container it searches. It can read documents but cannot upload or delete them.
- Give the separate indexer's identity a blob data contributor role on the container it updates. The indexer can read, write, and delete blobs, so use a narrower custom role if it only needs to add files and should not delete them.
- Keep the identities separate so write access for indexing does not also become write access for the assistant.

Role names and supported assignment scopes can differ by service. Check the target service's RBAC documentation when choosing the exact role and scope.

## Private networking

Use virtual networks, private endpoints, and public network access restrictions when the workload requires private connectivity or reduced public exposure. Make sure required service-to-service traffic and name resolution still work; network controls complement identity and RBAC rather than replacing them.

## Quick decision guide

1. Can the target service authenticate with Microsoft Entra ID? Prefer a managed identity over a stored key.
2. Which exact operations does the app need? Select the least powerful suitable role.
3. Which resource needs those operations? Assign access at that resource or a narrower supported scope.
4. Does the system require network isolation? Add private connectivity and restrict public access as appropriate.
5. If a secret is unavoidable, store it in a secret manager and limit who can retrieve it.
