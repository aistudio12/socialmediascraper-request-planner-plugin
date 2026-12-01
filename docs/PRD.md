# Request planner PRD

## Problem and users
Developers, analysts and creator researchers need to inspect required inputs
and estimated cost before authorizing social-data retrieval. This micro-skill
provides one planning workflow; it is not an execution agent or a multi-skill pack.

## Functional requirements
FR-1: Choose only an operation ID discovered in the installed catalog.
FR-2: Inspect its schema and ask for missing required user inputs.
FR-3: Return an actual offline preview with snapshot/cost caveats.
FR-4: Stop before any source retrieval or execution tool.
FR-5: Keep the local adapter and hosted OAuth endpoint distinct.

## Acceptance and validation
1. Exact three planning tool names are declared; no execute tool is allowed.
2. Marketplace validator accepts all eight metadata fields and seven sections.
3. Native plugin manifest validation accepts the local package.
4. Real protocol examples produce a preview, reject missing required input and
   leave paid execution disabled. Adapter tests are separate from chat evaluation.

The CLI manifest and schema checks do not establish semantic instruction
following by an LLM. No live client chat or paid retrieval is claimed. Host
permissions, network installation and snapshot aging remain explicit limits.

## Scope and delivery
A single instruction skill, README, native manifests, MIT license and this PRD.
No scripts, hooks, paid features, user telemetry or website changes. Publication
requires the upstream maintainer's source review and any exact-head CI gates.
