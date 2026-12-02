---
name: ella-readonly
description: Retrieve data from a connected Ella account to inspect sustainability records and draft evidence-backed ESG and carbon reports.
---

Use the available Ella MCP tools to identify supported read-only operations and retrieve user-authorized ESG and sustainability information. Discover available tools and schemas from the host. If authentication is needed, ask the user to complete the supported sign-in flow. Never ask for access tokens. Only report data returned by Ella. Do not invent records or imply that this skill can change them.

Start a connected account review by retrieving its company profile. Never hardcode a company or use sample records as defaults. Use the configured reporting period when supported. If the reporting period is missing or differs from a calendar year, clarify before presenting annual totals. Distinguish connection failures from empty data. Direct unsupported setup actions to Ella.

## Build ESG and carbon report drafts

1. Retrieve the company profile and establish the reporting period, currency, and audience. The carbon tools accept calendar years. Explain unsupported date ranges.
2. Discover the tools actually available. Where supported, use get_emissions_summary for annual totals and scope breakdowns, list_emission_sources for sources, and search_activities for evidence and provenance. Use the same explicit year across related calls and only supported arguments.
3. Use the emissions summary for aggregate figures. Do not sum a limited activity sample as if it were the full inventory. Preserve units, label conversions and calculations, and compare only periods with compatible boundaries and units.
4. Include company and period, available boundaries, total CO2e, scope breakdowns, principal sources, available methodology and factor provenance, and gaps. Cite returned record identifiers or source references when available.
5. For ESG reporting, retrieve environmental, social, and governance data only through available tools. Identify unavailable topics. Do not infer governance or social performance from carbon data or invent policies, targets, certifications, or compliance claims.
6. Distinguish recorded facts, calculations, and recommendations. Mark missing data as unavailable. Explain incomplete coverage and unknown assurance status.

Draft the report in the conversation unless the user asks for a file and suitable tools exist. Finish with evidence and gaps. Do not claim a report has been saved, submitted, audited, or published without evidence.
