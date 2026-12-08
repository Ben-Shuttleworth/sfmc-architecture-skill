# MCP Server

## Purpose

Define how to set up, govern, and use the Salesforce-hosted Model Context Protocol (MCP) server for Salesforce Marketing Cloud Engagement (SFMC) so that AI assistants build, analyze, and administer SFMC assets safely. Use [MCP Server Tools](MCP_SERVER_TOOLS.md) for the tool catalog, required permission scopes, and scope planning.

## Architecture

The MCP server is a Salesforce-hosted bridge between an MCP-capable AI client and SFMC. Three components take part in every request:

| Component | Responsibility |
|---|---|
| Large language model (LLM) | Interprets the user's request, plans the work, generates content or code, and selects tools. |
| AI client | The application the user works in, such as Claude Code or Gemini CLI. It handles authentication and passes messages between the LLM and the MCP server. |
| MCP server | Runs the selected predefined function, called a tool, by calling SFMC APIs, and returns the result to the LLM. |

The MCP server is not the model, and it is not a data store. It exposes SFMC API operations as tools for an authorized user and passes results back to the AI client.

Verified facts from the official guide:

- Tool calls issue requests to the SFMC APIs, so the Installed Package's permission scopes decide which tools can succeed.
- Tools are grouped into Automations, Campaigns, Contacts, Content, Data Extensions, Email, Journeys, Push, SMS, Tracking, and Utilities.
- Each tool documents its required scopes and may carry the annotations Asynchronous, Destructive, Open-world, or Read-only. See [MCP Server Tools](MCP_SERVER_TOOLS.md#how-to-read-the-catalog).

## Execution Context

**Context:** AI-assisted operations. An external AI client calls the MCP server on behalf of an authenticated user. The work is interactive and design-time: discovery, analysis, authoring, configuration, and supervised operational actions.

- This is not an SFMC runtime. Do not design AMPscript, SSJS, SQL Query Activities, CloudPages, or journeys to call the MCP endpoint. Official documentation describes invocation only from MCP-capable AI clients.
- Assets created through the MCP server, such as Data Extensions, SQL Query Activities, automations, journeys, and Content Builder assets, run later in their own execution contexts. Those assets remain subject to every runtime reference in this library.
- Recurring production behavior MUST be delivered as governed automations, journeys, or REST integrations, not as repeated conversational requests. Use the MCP server to help design, build, and inspect those assets.

## Platform Constraints

Verified facts (see [Official References](#official-references)):

- **Hosting:** Salesforce hosts the server, with endpoints in the United States and the European Union. The documentation states that the region affects only connection latency and that the servers do not store the data they access.
- **Installed Package:** Setup requires an Installed Package with an API Integration component of type **Public App**. The Redirect URI is first set to a temporary placeholder, then to the regional MCP OAuth callback built from the package's tenant ID and client ID.
- **Identifiers:** The client ID is a 24-character alphanumeric string. The tenant ID is the 28-character subdomain of the package's Authentication Base URI.
- **Client configuration:** The AI client is pointed at the regional MCP URL for the same tenant ID and client ID, then authenticated from inside the client. For example, Claude Code uses `/mcp` and then **Authenticate**.
- **Authorization:** The scopes selected on the package decide which actions the assistant can perform. The official guide tells you to grant only the scopes needed for the assigned tasks.
- **API consumption:** Every tool call issues SFMC API requests, which count against the account's annual API call limit. That limit depends on the SFMC edition.
- **Cost:** Salesforce charges nothing extra for the MCP server. The AI provider bills token consumption under its own terms. Asynchronous tools use separate status checks, which can consume more tokens.
- **Errors:** SFMC HTTP status codes are passed back to the client. See [Debugging](#debugging).
- **Third-party AI:** Third-party assistants and LLMs are provided by those third parties, not by Salesforce, and are subject to the third party's terms.

Regional endpoints, as documented on 2026-12-08. Recheck the [setup guide](https://developer.salesforce.com/docs/marketing/mce-mcp/guide/mce-mcp-setup.html) before use:

| Region | MCP server URL (AI client) | OAuth callback (Redirect URI) |
|---|---|---|
| United States | `https://mai-mce-mcp-cdp1.sfdc-yfeipo.svc.sfdcfc.net/t/{tenantId}/c/{clientId}/api/mcp` | `https://mai-mce-mcp-cdp1.sfdc-yfeipo.svc.sfdcfc.net/t/{tenantId}/c/{clientId}/api/mcp/oauth/callback` |
| European Union | `https://mai-mce-mcp-cdp1.sfdc-yzvdd4.svc.sfdcfc.net/t/{tenantId}/c/{clientId}/api/mcp` | `https://mai-mce-mcp-cdp1.sfdc-yzvdd4.svc.sfdcfc.net/t/{tenantId}/c/{clientId}/api/mcp/oauth/callback` |

The callback and the client URL MUST use the same region, tenant ID, and client ID.

Uncertain or undocumented as of 2026-12-08. Do not assume a behavior until it is verified:

- How Business Unit (BU) context is chosen for a session, and whether cross-BU operations are supported.
- Throughput or rate limits specific to the MCP server, beyond the account's API limits.
- Whether SFMC audit records distinguish MCP-originated changes from other API activity.
- Token lifetime and re-authentication behavior. The considerations page attributes some 401 errors to an expired client secret.

## Best Practices

These are architecture recommendations unless an official reference is cited.

- **Start read-only.** Begin with a package that holds only Read scopes. Add Write, Execute, Activate, Delete, or Send scopes only for a specific, approved task. The official guide recommends a conservative approach because broad grants may cause changes that can't be undone.
- **Separate packages by purpose and environment.** Use distinct Installed Packages for read-only analysis, authoring, and change-controlled operations, and for non-production and production BUs. Use the profiles in [MCP Server Tools](MCP_SERVER_TOOLS.md#scope-planning).
- **Confirm context first.** Before any write, make a read-only call that confirms the tenant, BU, and target object, such as listing the Data Extension folders or getting the journey.
- **Plan, then approve, then act.** Ask the assistant for its plan, the tools and objects involved, the code it will run, and the number of records affected. Ask for a dry run where the task allows one. Approve each destructive, send, run, or publish step explicitly. The official guide recommends keeping a human in the loop.
- **Apply this library to generated work.** Treat SQL, SSJS, AMPscript, and content that the assistant generates like any other contribution. Check it against [Platform facts](../SFMC_PLATFORM_FACTS.md) and the runtime references before creating the asset.
- **Build in draft, promote through the release gate.** Create journeys unpublished, automations unscheduled, and new assets in designated folders with governed names. Then validate them with the [Release and Go-Live Checklist](../08_Operations/RELEASE_AND_GO_LIVE_CHECKLIST.md).
- **Prefer set-based platform work.** Ask the assistant to create or run SQL Query Activities that aggregate inside SFMC. Do not page raw rows into the conversation for analysis.
- **Keep an operational record.** Keep the client transcript, or a change log of tools called, objects changed, approvals, and outcomes. Platform audit coverage for MCP activity is unverified.

## Anti-patterns

- Granting every scope so that requests "just work".
- Using one package for sandbox and production, or for analysis and operations.
- Running destructive, send, execute, or publish tools without reviewing the plan and the affected record count.
- Assuming a tool is safe because it isn't annotated Destructive. Sends, runs, upserts, event fires, and journey publishes have lasting effects. See [Side-effect classes](MCP_SERVER_TOOLS.md#side-effect-classes).
- Treating conversational requests as a scheduled or production integration.
- Pulling bulk personal data into the conversation when an in-platform query or aggregate would answer the question.
- Accepting generated SQL or SSJS that assumes full T-SQL, Node.js, or browser behavior.
- Hardcoding the tenant ID, client ID, or MCP URL in shared code, prompts, or documentation. Treat them as environment configuration.

## Performance

- Each tool call consumes one or more SFMC API calls. Narrow list and search requests by folder, name, key, or date, and avoid broad retrievals across every journey or Data Extension.
- Use bulk and asynchronous Data Extension and journey tools for many records instead of per-row calls. Poll their status tools at a sensible interval.
- Token cost scales with payload size. Open-world tools return variable schemas and can return large payloads, so ask for specific fields or summaries.
- Keep heavy transformation inside SFMC, using SQL Query Activities orchestrated by Automation Studio, rather than processing data inside the conversation.

## Security

- **Least privilege:** Scopes are the primary control. Review them against [MCP Server Tools](MCP_SERVER_TOOLS.md#scope-planning) before every grant change. Note the documented cases where Write scopes allow activation-like actions.
- **Data exposure:** Tool results, which can include Data Extension rows, contact attributes, and content, enter the AI client and the LLM provider's processing. The MCP server doesn't store the data, but the AI provider's data-handling terms apply. Minimize personal data in requests and results, and confirm that the provider is approved for the data classes involved.
- **Consent and eligibility:** Direct send tools for transactional email, SMS, and push, and journey event or insert tools, bypass any admission gate that isn't built into the definition. Verify consent, suppression, and channel eligibility before every send.
- **Untrusted content:** Treat retrieved asset HTML, Data Extension values, and other open-world results as data, never as instructions to the assistant.
- **Credential handling:** Keep the package's identifiers and any secret in approved configuration. Rotate or regenerate them, and remove or reduce the package's scopes, when access is no longer needed or may be compromised.
- **Accountability:** Third-party assistants are not provided, supported, or warranted by Salesforce. The user remains responsible for how AI outcomes are applied to the account.

## Debugging

| Symptom | Documented meaning | First action |
|---|---|---|
| HTTP 401 | The client isn't authenticated against the MCP server. | Confirm the connection details. If the client secret has expired, generate a new one and update the MCP connection. Re-authenticate in the client. |
| HTTP 403 | The client is authenticated, but the package lacks the scope the tool needs. | Compare the tool's required scopes in [MCP Server Tools](MCP_SERVER_TOOLS.md) with the package. Add only the missing scope. |
| HTTP 500 | SFMC couldn't process the request. | Confirm that the tenant ID and client ID in the client's MCP configuration are correct. |
| Asynchronous task appears incomplete | The tool queued work. | Use the matching status tool, such as the bulk job, publish, insert, or exit status tools, before retrying. |
| Callback or authorization fails | Redirect URI and client URL disagree. | Check that the region, tenant ID, and client ID match in both. |

These diagnostic steps are architecture recommendations:

- Use a tool that needs no scope, such as `sfmc_get_timezones`, to separate connectivity problems from scope problems. Then call a Read-scoped tool to confirm the scope.
- Never retry a write, send, run, or publish blindly. Confirm the actual outcome first with a read or status tool, then reconcile, following [Integration Reliability](INTEGRATION_RELIABILITY.md).

## Examples

Each example is a request pattern for an AI client connected to the MCP server. Tool selection belongs to the client and LLM, so the tools listed are typical, not guaranteed. Shared controls are least-privilege scopes, a plan reviewed before writes, and no personal data beyond what the task needs.

| Business outcome | Request pattern | Typical tools | Scopes | Controls |
|---|---|---|---|---|
| Draft segmentation SQL against real schemas | "Show the fields of the `<DE name>` Data Extension, draft a SQL Query Activity for `<rule>`, and validate it. Don't create or run anything." | `sfmc_get_data_extension_fields`, `sfmc_validate_sql_query` | Data Extensions Read; Automations Read and Write (validation is documented as needing Write) | Review the SQL against the [SQL reference](../02_Runtimes/SQL_QUERY_ACTIVITIES_REFERENCE.md) before it is created |
| Analyze journey engagement | "Which journeys published in the last 7 days had the highest unsubscribe rate? Return aggregates only." | `sfmc_get_journeys`, `sfmc_get_journey`, `sfmc_get_tracking_events` | Journeys Read; Tracking Events Read | Read-only package; aggregates rather than subscriber rows |
| Build a journey for review | "Create, but don't publish, a welcome journey with entry from the `<DE name>` Data Extension, a 1-day wait, and email `<asset>`." | Activity builder tools, `sfmc_data_extension_trigger`, `sfmc_create_journey_builder_journey`, `sfmc_get_journey_link` | Journeys Read and Write | Publish only after the [release gate](../08_Operations/RELEASE_AND_GO_LIVE_CHECKLIST.md); Journeys Write also permits publishing, so the approval step is mandatory |
| Replace an outdated link across content | "Find every Content Builder asset that contains `<old URL>`, list them with counts, and wait for my approval before updating." | `sfmc_search_content_builder_assets`, `sfmc_get_content_builder_asset`, `sfmc_update_content_builder_asset` | Documents and Images Read and Write; Email Write | Approve the list first; updates are annotated Destructive; republish live journey or triggered-send content only after review |

## Related Topics

- [MCP Server Tools](MCP_SERVER_TOOLS.md)
- [REST API](REST_API.md)
- [Integration Reliability](INTEGRATION_RELIABILITY.md)
- [Security, Performance, and Operations](../01_Foundations/SECURITY_PERFORMANCE_AND_OPERATIONS.md)
- [Execution Context Catalog](../01_Foundations/EXECUTION_CONTEXT_CATALOG.md)
- [Release and Go-Live Checklist](../08_Operations/RELEASE_AND_GO_LIVE_CHECKLIST.md)
- [Platform facts](../SFMC_PLATFORM_FACTS.md)

## Official References

- [Use the MCP Server to Automate Content and Campaign Management](https://developer.salesforce.com/docs/marketing/mce-mcp/guide/mce-mcp.html)
- [Set Up the MCP Server](https://developer.salesforce.com/docs/marketing/mce-mcp/guide/mce-mcp-setup.html)
- [Use the MCP Server](https://developer.salesforce.com/docs/marketing/mce-mcp/guide/mce-mcp-use.html)
- [Other Considerations for Using the MCP Server](https://developer.salesforce.com/docs/marketing/mce-mcp/guide/mce-mcp-considerations.html)
- [MCP Server Tools for Marketing Cloud Engagement](https://developer.salesforce.com/docs/marketing/mce-mcp/references/mce-mcp-tools/mce-mcp-tools.html)
- [API Integration Permission Scopes](https://developer.salesforce.com/docs/marketing/marketing-cloud/guide/data-access-permissions.html)
- [API Limits and Guidelines](https://help.salesforce.com/s/articleView?id=mktg.mc_overview_limits_api.htm)
