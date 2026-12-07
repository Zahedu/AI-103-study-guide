# Foundry CI/CD: quick reference

CI/CD automates the path from a code change to a validated release.

## Pipeline stages

1. **Source control:** Keep application code, workflow definitions, and deployment configuration in version control.
2. **Continuous integration:** Run build, lint, and other checks for proposed or committed changes.
3. **Continuous delivery/deployment:** Authenticate to Azure, configure the target Foundry environment, and deploy the app or agent.
4. **Post-deployment validation:** Run a smoke test that sends a representative request and checks for a usable response.

## Environment and identity

- Keep environment-specific values such as project endpoint, region, and model deployment name in pipeline variables or environment configuration.
- Keep credentials out of source control. Prefer OpenID Connect (OIDC) federation where supported: the pipeline exchanges a short-lived identity token for Azure access instead of storing a long-lived client secret.
- Grant the pipeline identity only the Azure roles and resource access required for its deployment path.
- Use separate development, test, and production environments; protect production with approval and branch rules where appropriate.

## Infrastructure and application releases

Provisioning creates or updates Azure infrastructure. Application deployment publishes the changed code or agent definition. When infrastructure is unchanged and managed separately, an application-only release can avoid repeating provisioning. Keep the stages repeatable and ensure each environment receives the intended configuration.

## Example

A GitHub Actions workflow can authenticate through OIDC, deploy a hosted agent to a Foundry project, then invoke it with a smoke-test prompt. Fail the workflow if the response is empty or otherwise fails the defined check. A successful deployment command alone does not establish that the agent works.

## Exam cue

If deployment succeeds but the agent may be unhealthy, add a post-deployment smoke test that invokes the agent and validates its response.
