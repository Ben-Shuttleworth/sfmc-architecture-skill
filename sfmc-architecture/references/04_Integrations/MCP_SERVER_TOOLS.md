# MCP Server Tools

## Purpose

Catalog the tools that the Salesforce Marketing Cloud Engagement (SFMC) Model Context Protocol (MCP) server exposes, the Installed Package permission scopes each tool requires, and its documented behavior annotations. Use this catalog to plan least-privilege access and to judge the risk of a request before an AI assistant acts. For setup, governance, and usage, see [MCP Server](MCP_SERVER.md).

## Execution Context

AI-assisted operations through an external MCP-capable AI client. See [MCP Server](MCP_SERVER.md#execution-context). Every tool calls SFMC APIs and consumes the account's API allocation. Assets that tools create run later in their own execution contexts.

## Platform Constraints

- Tool names, required scopes, and annotations were taken from the official tool reference on **2026-12-08**. Salesforce may add, rename, or re-scope tools, so recheck the [category pages](#official-references) before changing a package's scopes or relying on a specific tool.
- A tool fails with HTTP 403 when the package lacks any of its required scopes.
- The AI client and LLM select tools. A user requests outcomes, not specific tool calls, so the controls in [MCP Server](MCP_SERVER.md#best-practices) still apply.

## How to read the catalog

### Annotations

The official reference uses four annotations. The definitions below summarize that reference:

| Code | Annotation | Meaning |
|---|---|---|
| `RO` | Read-only | The tool doesn't modify objects. |
| `OW` | Open-world | The tool works with objects that have no fixed schema, so result shapes vary. For example, Data Extension fields differ per Data Extension. |
| `DES` | Destructive | The tool changes data irreversibly. Ask for a dry run, or for the code it will execute, before use. |
| `ASYNC` | Asynchronous | The tool queues work. A separate status tool reports progress, which can consume more tokens. |

A dash (—) means the official reference lists no annotation. That does not mean the tool is free of side effects. See [Side-effect classes](#side-effect-classes).

### Scope shorthand

Codes are library shorthand only. Each maps to the scope label shown in the Installed Package's API Integration component. The official tool reference writes these labels with `|` separators, for example `Automation | Automations | Read`.

| Code | Installed Package scope | Code | Installed Package scope |
|---|---|---|---|
| `AUT-R` | Automation › Automations › Read | `DE-R` | Data › Data Extensions › Read |
| `AUT-W` | Automation › Automations › Write | `DE-W` | Data › Data Extensions › Write |
| `AUT-X` | Automation › Automations › Execute | `TRK-R` | Data › Tracking Events › Read |
| `JRN-R` | Automation › Journeys › Read | `EML-R` | Channels › Email › Read |
| `JRN-W` | Automation › Journeys › Write | `EML-W` | Channels › Email › Write |
| `JRN-D` | Automation › Journeys › Delete | `EML-S` | Channels › Email › Send |
| `JRN-A` | Automation › Journeys › Activate/Stop/Pause/Resume/Send/Schedule | `SMS-R` | Channels › SMS › Read |
| `CMP-R` | Hub › Campaigns › Read | `SMS-W` | Channels › SMS › Write |
| `CMP-W` | Hub › Campaigns › Write | `SMS-S` | Channels › SMS › Send |
| `CON-R` | Contacts › List and Subscribers › Read | `PSH-S` | Channels › Push › Send |
| `CON-W` | Contacts › List and Subscribers › Write | `None` | No scope required |
| `SAV-W` | Assets › Saved Content › Write | `DOC-R` | Assets › Documents and Images › Read |
| `DOC-W` | Assets › Documents and Images › Write | | |

## Scope planning

These profiles are architecture recommendations derived from the documented scopes. Grant a profile only to the Installed Package used for that purpose and environment.

| Profile | Intended work | Scopes | Deliberately excluded |
|---|---|---|---|
| Read-only analyst | Inventory, schema discovery, engagement analysis, design review | `AUT-R`, `JRN-R`, `CMP-R`, `CON-R`, `DOC-R`, `DE-R`, `TRK-R`, `EML-R`, `SMS-R` | Every Write, Execute, Delete, Activate, and Send scope |
| Content author | Create and update Content Builder assets and folders | `DOC-R`, `DOC-W`, `SAV-W`, `EML-R`, `EML-W` | `EML-S`, Journey and Automation scopes |
| Data builder | Data Extension design, SQL Query Activity authoring | `DE-R`, `DE-W`, `AUT-R`, `AUT-W` | `AUT-X` in production; `CON-W` |
| Journey designer | Build journeys and event definitions for review | `JRN-R`, `JRN-W`, `DE-R`, `DOC-R`, `EML-R` | `JRN-A`, `JRN-D`, Send scopes |
| Change-controlled operator | Run, publish, pause, stop, send, or delete after approval | The needed subset of `AUT-X`, `JRN-A`, `JRN-D`, `EML-S`, `SMS-S`, `PSH-S`, `CON-W` | Anything the approved change doesn't need |

Documented scope behaviors to account for:

- **`JRN-W` allows activation-like actions.** `sfmc_publish_journey`, `sfmc_fire_journey_event`, `sfmc_insert_contacts_into_journey_async`, `sfmc_exit_contact_from_journey`, and the content-republish tools require only `JRN-R` and `JRN-W`. A journey designer package can therefore publish journeys and inject contacts. Keep the approval step mandatory, and keep production `JRN-W` packages under change control.
- **`AUT-W` controls schedules and triggers.** `sfmc_update_automation_trigger` and the file-trigger tools need only `AUT-R` and `AUT-W`, so a Write package can turn scheduled or file-triggered processing on or off.
- **`CON-W` allows contact deletion.** `sfmc_delete_contacts` needs only `CON-W`, the same scope as `sfmc_update_contact_attributes`. Treat this scope as high risk.
- **SQL validation needs Write.** `sfmc_validate_sql_query` is annotated read-only but is documented as requiring `AUT-W`, so a strict read-only package can't validate SQL.
- **Content scopes are split.** Content creation tools require `SAV-W`, and `EML-W` for email-type assets. Retrieval, update, and folder tools use `DOC-R` and `DOC-W`.
- **Some scopes look narrower than the operation.** For example, `sfmc_create_event_definition` lists only `JRN-R`. Treat such entries as documented but unverified, and test them in a non-production Business Unit.

## Side-effect classes

This is an architecture classification for approval decisions, not a Salesforce annotation. Require explicit human approval for every tool outside the first row.

| Class | Tools | Approval stance |
|---|---|---|
| Read or in-memory only | All `RO` tools, and the journey activity builders (`sfmc_decision_split_activity`, `sfmc_email_activity`, `sfmc_sms_activity`, `sfmc_wait_activity`, `sfmc_random_split_activity`, `sfmc_engagement_decision_activity`, `sfmc_einstein_sto_activity`, `sfmc_einstein_engagement_frequency_activity`), which construct an activity in memory for a later create or update | No approval needed; still minimize personal data returned |
| Create | `sfmc_create_*` tools, `sfmc_api_event_trigger`, `sfmc_data_extension_trigger`, `sfmc_associate_campaign_asset`, `sfmc_create_mobileconnect_keyword` | Confirm the folder, naming, BU, and that no duplicate exists |
| Data change, not annotated `DES` | `sfmc_upsert_data_extension_record`, `sfmc_bulk_upsert_data_extension_rows`, `sfmc_bulk_upsert_data_event_rows` | Confirm the target, key, and row count; reconcile afterward |
| Run or execute | `sfmc_run_automation`, `sfmc_run_automation_activities`, `sfmc_run_automation_activities_by_key`, `sfmc_run_sql_query`, `sfmc_execute_script_activity`, `sfmc_start_automation_file_transfer` | Review the activity's target action, such as an overwrite, and any send steps; review SSJS before execution |
| Customer-facing or live | `sfmc_send_transactional_email`, `sfmc_send_outbound_sms_message`, `sfmc_send_push_notification`, `sfmc_fire_journey_event`, `sfmc_insert_contacts_into_journey_async`, `sfmc_publish_journey`, `sfmc_resume_journey`, `sfmc_exit_contact_from_journey`, `sfmc_republish_journey_content`, `sfmc_refresh_transactional_email`, `sfmc_republish_triggered_send` | Verify consent, suppression, audience, and content first; these effects can't be recalled |
| Destructive (`DES`) | Every tool annotated `DES` in the catalog | Dry run or plan review, affected-record count, and explicit approval |

## Tool catalog

### Automations

| Tool | Purpose | Annotations | Scopes |
|---|---|---|---|
| `sfmc_create_automation` | Create an automation | — | `AUT-R`, `AUT-W` |
| `sfmc_create_automation_file_transfer` | Create a File Transfer activity | — | `AUT-R`, `AUT-W` |
| `sfmc_create_ftp_location` | Create a file transfer location | — | `AUT-R`, `AUT-W` |
| `sfmc_create_sql_query` | Create a SQL Query Activity | — | `AUT-R`, `AUT-W` |
| `sfmc_delete_automation_file_transfer` | Delete a File Transfer activity | `DES` | `AUT-W` |
| `sfmc_delete_ftp_location` | Deactivate a file transfer location | `DES` | `AUT-W` |
| `sfmc_execute_script_activity` | Run an SSJS Script Activity | — | `AUT-R`, `AUT-X` |
| `sfmc_get_automation` | Get one automation | `RO`, `OW` | `AUT-R` |
| `sfmc_get_automation_categories` | List automation folders | `RO`, `OW` | `AUT-R` |
| `sfmc_get_automation_file_transfer` | Get one File Transfer activity | `RO`, `OW` | `AUT-R` |
| `sfmc_get_automation_file_transfers` | List File Transfer activities | `RO`, `OW` | `AUT-R` |
| `sfmc_get_automation_filters` | List Filter activities | `RO`, `OW` | `AUT-R` |
| `sfmc_get_automation_filter_definitions` | List filter definitions used by Filter activities | `RO`, `OW` | `AUT-R` |
| `sfmc_get_automation_ftp_locations` | List file transfer locations | `RO`, `OW` | `AUT-R` |
| `sfmc_get_automation_imports` | List Import File activities | `RO`, `OW` | `AUT-R` |
| `sfmc_get_automation_instance` | Get one automation run instance | `RO`, `OW` | `AUT-R` |
| `sfmc_get_automation_scripts` | List SSJS Script Activities | `RO`, `OW` | `AUT-R` |
| `sfmc_get_automation_trigger_status` | Check the status of a trigger request | `RO`, `OW` | `AUT-R` |
| `sfmc_get_automations` | List automations | `RO`, `OW` | `AUT-R` |
| `sfmc_get_ftp_location` | Get one file transfer location | `RO`, `OW` | `AUT-R` |
| `sfmc_get_sql_queries` | List SQL Query Activities | `RO`, `OW` | `AUT-R` |
| `sfmc_get_sql_query` | Get one SQL Query Activity | `RO`, `OW` | `AUT-R` |
| `sfmc_run_automation` | Start an automation now | — | `AUT-R`, `AUT-X` |
| `sfmc_run_automation_activities` | Run selected activities of an automation, by ID | — | `AUT-R`, `AUT-X` |
| `sfmc_run_automation_activities_by_key` | Run selected activities of an automation, by external key | — | `AUT-R`, `AUT-X` |
| `sfmc_run_sql_query` | Run a SQL Query Activity | — | `AUT-R`, `AUT-X` |
| `sfmc_start_automation_file_transfer` | Run a File Transfer activity now | — | `AUT-R`, `AUT-X` |
| `sfmc_update_automation` | Change an automation | `DES` | `AUT-R`, `AUT-W` |
| `sfmc_update_automation_file_transfer` | Change a File Transfer activity | `DES` | `AUT-R`, `AUT-W` |
| `sfmc_update_automation_file_trigger` | Turn an automation's file trigger on or off, by ID | `DES` | `AUT-R`, `AUT-W` |
| `sfmc_update_automation_file_trigger_by_key` | Turn an automation's file trigger on or off, by external key | `DES` | `AUT-R`, `AUT-W` |
| `sfmc_update_automation_trigger` | Turn an automation's schedule on or off | `DES` | `AUT-R`, `AUT-W` |
| `sfmc_update_ftp_location` | Change a file transfer location | `DES` | `AUT-R`, `AUT-W` |
| `sfmc_update_sql_query` | Change a SQL Query Activity | `DES` | `AUT-R`, `AUT-W` |
| `sfmc_validate_sql_query` | Check SQL query text for validity | `RO`, `OW` | `AUT-R`, `AUT-W` |

### Campaigns

| Tool | Purpose | Annotations | Scopes |
|---|---|---|---|
| `sfmc_associate_campaign_asset` | Link assets to a campaign | — | `CMP-W` |
| `sfmc_create_campaign` | Create a campaign | — | `CMP-W` |
| `sfmc_delete_campaign` | Delete a campaign | `DES` | `CMP-W` |
| `sfmc_get_campaign` | Get one campaign | `RO`, `OW` | `CMP-R` |
| `sfmc_get_campaign_assets` | List a campaign's linked assets | `RO`, `OW` | `CMP-R` |
| `sfmc_get_campaigns` | List campaigns | `RO`, `OW` | `CMP-R` |
| `sfmc_remove_campaign_asset` | Unlink an asset from a campaign | `DES` | `CMP-W` |
| `sfmc_update_campaign` | Change a campaign | `DES` | `CMP-W` |

### Contacts

| Tool | Purpose | Annotations | Scopes |
|---|---|---|---|
| `sfmc_delete_contacts` | Delete contacts with their attribute data | `DES` | `CON-W` |
| `sfmc_get_attribute_set_by_name` | Read data from a named attribute set | — | `CON-R` |
| `sfmc_get_attribute_set_definition` | Get one attribute set definition | — | `CON-R` |
| `sfmc_get_attribute_set_definitions` | List attribute set definitions in the contact model | — | `CON-R` |
| `sfmc_get_contact_key_by_email_address` | Look up contact keys for an email address | `RO`, `OW` | `CON-R` |
| `sfmc_get_email_subscription_status` | Get a subscriber's email subscription status | `RO`, `OW` | `CON-R` |
| `sfmc_get_list_subscribers` | List the members of a classic list | `RO`, `OW` | `CON-R` |
| `sfmc_get_push_opt_in_status_by_subscriber_key` | Get a subscriber's push opt-in status | `RO`, `OW` | `CON-R` |
| `sfmc_retrieve_contact_status` | Get a contact's status | `RO`, `OW` | `CON-R` |
| `sfmc_search_attributes` | Search across attribute sets | `RO`, `OW` | `CON-R` |
| `sfmc_update_contact_attributes` | Change attribute values in the contact profile or a Data Extension | `DES` | `CON-W` |

### Content

| Tool | Purpose | Annotations | Scopes |
|---|---|---|---|
| `sfmc_create_content_builder_asset` | Create a Content Builder asset | — | `SAV-W`, `EML-W` |
| `sfmc_create_content_folder` | Create a Content Builder folder | — | `SAV-W` |
| `sfmc_create_email` | Create an HTML email asset | — | `SAV-W`, `EML-W` |
| `sfmc_create_email_template` | Create an email template asset | — | `SAV-W`, `EML-W` |
| `sfmc_create_sms` | Create an SMS message asset | — | `SAV-W` |
| `sfmc_delete_content_folder` | Delete a Content Builder folder | `DES` | `DOC-W` |
| `sfmc_get_content_assets` | Find assets with simple filters | `RO`, `OW` | `DOC-R` |
| `sfmc_get_content_builder_asset` | Get one asset by ID | `RO`, `OW` | `DOC-R` |
| `sfmc_get_content_builder_asset_types` | List asset types with their numeric IDs | `RO`, `OW` | `DOC-R` |
| `sfmc_get_content_categories` | List Content Builder folders | `RO`, `OW` | `DOC-R` |
| `sfmc_search_content_builder_assets` | Find assets with advanced queries | `RO`, `OW` | `DOC-R` |
| `sfmc_update_content_builder_asset` | Change an asset | `DES` | `DOC-W`, `EML-W` |
| `sfmc_update_content_folder` | Rename or move a folder | `DES` | `DOC-W` |

### Data Extensions

| Tool | Purpose | Annotations | Scopes |
|---|---|---|---|
| `sfmc_bulk_upsert_data_extension_rows` | Upsert many rows as an asynchronous bulk job | `ASYNC` | `DE-W` |
| `sfmc_bulk_upsert_data_event_rows` | Upsert a batch of rows, by Data Extension external key | — | `DE-W` |
| `sfmc_clear_data_extension_data` | Remove every row from a Data Extension | `DES` | `DE-W` |
| `sfmc_create_data_extension` | Create a Data Extension | — | `DE-W` |
| `sfmc_create_data_extension_field_async` | Add fields to a Data Extension | `ASYNC` | `DE-W` |
| `sfmc_delete_data_extension` | Delete a Data Extension | `DES` | `DE-W` |
| `sfmc_get_bulk_job_status` | Check an asynchronous bulk job's status | `RO`, `OW` | `DE-R` |
| `sfmc_get_bulk_job_results` | Get a completed bulk job's results | `RO`, `OW` | `DE-R` |
| `sfmc_get_data_extension` | Get one Data Extension | `RO`, `OW` | `DE-R` |
| `sfmc_get_data_extension_fields` | Get a Data Extension's field definitions | `RO`, `OW` | `DE-R` |
| `sfmc_get_data_extension_folders` | List Data Extension folders | `RO`, `OW` | `DE-R` |
| `sfmc_get_data_extension_link` | Build a direct UI link to a Data Extension | `RO`, `OW` | `None` |
| `sfmc_get_data_extensions` | Search and list Data Extensions | `RO`, `OW` | `DE-R` |
| `sfmc_get_data_extensions_by_category` | List the Data Extensions in a folder | `RO`, `OW` | `DE-R` |
| `sfmc_query_data_extension_rows` | Read rows by external key, with filtering and pagination | `RO`, `OW` | `DE-R` |
| `sfmc_retrieve_data_extension_record` | Read one row | `RO`, `OW` | `DE-R` |
| `sfmc_update_data_extension` | Change a Data Extension's properties | `DES` | `DE-W` |
| `sfmc_update_data_extension_field_async` | Change Data Extension fields asynchronously | `DES`, `ASYNC` | `DE-W` |
| `sfmc_upsert_data_extension_record` | Update a row, or insert it if it's missing | — | `DE-W` |

### Email

| Tool | Purpose | Annotations | Scopes |
|---|---|---|---|
| `sfmc_create_email_send_definition` | Create a transactional email send definition | — | `EML-W` |
| `sfmc_create_triggered_send_definition` | Create a triggered send definition | — | `EML-W` |
| `sfmc_get_transactional_send_status` | Check a transactional email send request's status | `RO`, `OW` | `EML-R` |
| `sfmc_get_triggered_send_summary` | Get triggered send metrics, such as sends, opens, clicks, and bounces | `RO`, `OW` | `EML-R` |
| `sfmc_send_transactional_email` | Send a transactional email through a message definition | — | `EML-S` |

### Journeys

| Tool | Purpose | Annotations | Scopes |
|---|---|---|---|
| `sfmc_api_event_trigger` | Create an API event entry trigger | — | `JRN-R`, `JRN-W` |
| `sfmc_create_event_definition` | Define a journey entry event | — | `JRN-R` |
| `sfmc_create_journey` | Pick the journey type and route to the matching creation tool | — | `JRN-R`, `JRN-W` |
| `sfmc_create_journey_builder_journey` | Create a journey | — | `JRN-R`, `JRN-W` |
| `sfmc_data_extension_trigger` | Create a Data Extension entry trigger | — | `JRN-R`, `JRN-W` |
| `sfmc_decision_split_activity` | Build a decision split activity in memory | — | `JRN-R` |
| `sfmc_delete_event_definition` | Delete an event definition | `DES` | `JRN-R`, `JRN-D` |
| `sfmc_delete_journey` | Delete a journey | `DES` | `JRN-R`, `JRN-D` |
| `sfmc_einstein_engagement_frequency_activity` | Build an Einstein Engagement Frequency activity in memory | — | `JRN-R` |
| `sfmc_einstein_sto_activity` | Build an Einstein Send Time Optimization activity in memory | — | `JRN-R` |
| `sfmc_email_activity` | Build an email activity in memory | — | `JRN-R` |
| `sfmc_engagement_decision_activity` | Build an engagement decision activity in memory | — | `JRN-R` |
| `sfmc_exit_contact_from_journey` | Remove a contact from an active journey | — | `JRN-R`, `JRN-W` |
| `sfmc_exit_contact_from_journey_status` | Check a contact-removal request's status | `RO`, `OW` | `JRN-R` |
| `sfmc_fire_journey_event` | Fire an event that admits a contact or releases a wait | — | `JRN-R`, `JRN-W` |
| `sfmc_get_event_definition` | Get one event definition, by ID or key | `RO`, `OW` | `JRN-R` |
| `sfmc_get_event_definitions` | List event definitions | `RO`, `OW` | `JRN-R` |
| `sfmc_get_journey` | Get a journey's full configuration | `RO`, `OW` | `JRN-R` |
| `sfmc_get_journey_link` | Build a direct Journey Builder UI link | `RO`, `OW` | `None` |
| `sfmc_get_journey_publish_status` | Check a journey's publish status | `RO`, `OW` | `JRN-R` |
| `sfmc_get_journey_versions` | List a journey's versions | `RO`, `OW` | `JRN-R` |
| `sfmc_get_journeys` | List journeys | `RO`, `OW` | `JRN-R` |
| `sfmc_insert_contacts_into_journey_async` | Add a batch of contacts to a journey asynchronously | `ASYNC` | `JRN-R`, `JRN-W` |
| `sfmc_insert_contacts_into_journey_status` | Check a batch insertion's status | `RO`, `OW` | `JRN-R` |
| `sfmc_pause_journey` | Pause a running journey | — | `JRN-R`, `JRN-A` |
| `sfmc_publish_journey` | Publish a journey version asynchronously | `ASYNC` | `JRN-R`, `JRN-W` |
| `sfmc_random_split_activity` | Build a random split activity in memory | — | `JRN-R` |
| `sfmc_refresh_transactional_email` | Refresh content for a transactional email send definition | — | `JRN-R`, `JRN-W` |
| `sfmc_republish_journey_content` | Refresh all email content in a running journey without a new version | — | `JRN-R`, `JRN-W` |
| `sfmc_republish_triggered_send` | Refresh content for a classic triggered send definition | — | `JRN-R`, `JRN-W` |
| `sfmc_resume_journey` | Resume a paused journey | — | `JRN-R`, `JRN-A` |
| `sfmc_sms_activity` | Build an SMS activity in memory | — | `JRN-R` |
| `sfmc_stop_journey` | Stop a running journey permanently | `DES` | `JRN-R`, `JRN-A` |
| `sfmc_update_event_definition` | Change an event definition | `DES` | `JRN-R`, `JRN-W` |
| `sfmc_update_journey` | Change a journey's content | `DES` | `JRN-R`, `JRN-W` |
| `sfmc_wait_activity` | Build a wait activity in memory | — | `JRN-R` |

### Push

| Tool | Purpose | Annotations | Scopes |
|---|---|---|---|
| `sfmc_send_push_notification` | Send a push notification to a contact now | `OW` | `PSH-S` |

### SMS

| Tool | Purpose | Annotations | Scopes |
|---|---|---|---|
| `sfmc_create_mobileconnect_keyword` | Create a MobileConnect keyword | — | `SMS-W` |
| `sfmc_create_sms_definition` | Create a transactional SMS message definition | — | `SMS-W` |
| `sfmc_create_sms_send_definition` | Create a transactional SMS send definition | — | `SMS-W` |
| `sfmc_get_mobileconnect_codes` | Get MobileConnect short-code and long-code configuration | `RO`, `OW` | `SMS-R` |
| `sfmc_get_sms_definition` | Get one SMS message definition, by key | `RO`, `OW` | `SMS-R` |
| `sfmc_get_sms_definitions` | List transactional SMS message definitions | `RO`, `OW` | `SMS-R` |
| `sfmc_get_sms_subscription_status` | Get subscription status for an SMS message definition | `RO`, `OW` | `SMS-R` |
| `sfmc_send_outbound_sms_message` | Send a transactional SMS message now | `OW` | `SMS-S` |

### Tracking

| Tool | Purpose | Annotations | Scopes |
|---|---|---|---|
| `sfmc_get_tracking_events` | Get tracking and engagement data for an email | `RO`, `OW` | `TRK-R` |

### Utilities

| Tool | Purpose | Annotations | Scopes |
|---|---|---|---|
| `sfmc_describe_object` | Describe an object's properties | `RO`, `OW` | `None` |
| `sfmc_get_lists` | List subscriber lists | `RO`, `OW` | `CON-R` |
| `sfmc_get_send_classifications` | List send classifications | `RO`, `OW` | `EML-R` |
| `sfmc_get_sender_profiles` | List sender profiles | `RO`, `OW` | `EML-R` |
| `sfmc_get_timezones` | List SFMC time zones | `RO`, `OW` | `None` |

## Related Topics

- [MCP Server](MCP_SERVER.md)
- [Automation Studio](../03_Channels_and_Orchestration/AUTOMATION_STUDIO.md)
- [Journey Builder](../03_Channels_and_Orchestration/JOURNEY_BUILDER.md)
- [Data Extensions](../05_Data_Architecture/DATA_EXTENSIONS.md)
- [Contact and Subscriber Model](../05_Data_Architecture/CONTACT_AND_SUBSCRIBER_MODEL.md)
- [Email Content and Delivery](../03_Channels_and_Orchestration/EMAIL_CONTENT_AND_DELIVERY.md)
- [Mobile Messaging](../03_Channels_and_Orchestration/MOBILE_MESSAGING.md)

## Official References

- [MCP Server Tools for Marketing Cloud Engagement (Summary)](https://developer.salesforce.com/docs/marketing/mce-mcp/references/mce-mcp-tools/mce-mcp-tools.html)
- [Automations](https://developer.salesforce.com/docs/marketing/mce-mcp/references/mce-mcp-tools/mce-mcp-tools-automations.html)
- [Campaigns](https://developer.salesforce.com/docs/marketing/mce-mcp/references/mce-mcp-tools/mce-mcp-tools-campaigns.html)
- [Contacts](https://developer.salesforce.com/docs/marketing/mce-mcp/references/mce-mcp-tools/mce-mcp-tools-contacts.html)
- [Content](https://developer.salesforce.com/docs/marketing/mce-mcp/references/mce-mcp-tools/mce-mcp-tools-content.html)
- [Data Extensions](https://developer.salesforce.com/docs/marketing/mce-mcp/references/mce-mcp-tools/mce-mcp-tools-data-extensions.html)
- [Email](https://developer.salesforce.com/docs/marketing/mce-mcp/references/mce-mcp-tools/mce-mcp-tools-email.html)
- [Journeys](https://developer.salesforce.com/docs/marketing/mce-mcp/references/mce-mcp-tools/mce-mcp-tools-journeys.html)
- [Push](https://developer.salesforce.com/docs/marketing/mce-mcp/references/mce-mcp-tools/mce-mcp-tools-push.html)
- [SMS](https://developer.salesforce.com/docs/marketing/mce-mcp/references/mce-mcp-tools/mce-mcp-tools-sms.html)
- [Tracking](https://developer.salesforce.com/docs/marketing/mce-mcp/references/mce-mcp-tools/mce-mcp-tools-tracking.html)
- [Utilities](https://developer.salesforce.com/docs/marketing/mce-mcp/references/mce-mcp-tools/mce-mcp-tools-utilities.html)
- [API Integration Permission Scopes](https://developer.salesforce.com/docs/marketing/marketing-cloud/guide/data-access-permissions.html)
