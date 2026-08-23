# F88 Agentic Energy Systems

**Maturity:** L3 Gold Standard  
**Version:** 1.0.0

A governed five-agent reference architecture for energy-system planning across grid constraints, demand, generation portfolios, storage, reliability, scenario analysis, evidence discipline, uncertainty, and qualified human approval.

F88 is designed as a reusable multi-agent engineering reference for evaluating energy-system plans without granting the system operational authority over the electric grid. It keeps planning assumptions, capacity data, demand profiles, reliability criteria, scenarios, uncertainty, and evidence provenance explicit and reviewable.

This repository supports planning and analysis. It does not issue dispatch instructions, control generation, operate breakers, change protection settings, autonomously bid into electricity markets, shed load, or replace qualified power-system engineering and operating authority.

## Energy-system analysis lifecycle

```text
system definition + demand
          |
          v
     grid planning
          |
          v
    generation mix
          |
          v
       storage
          |
          v
     reliability
          |
          v
 evidence + uncertainty
          |
          v
 qualified human approval
```

The workflow is fail closed. Reliability violations, unresolved resource-adequacy gaps, invalid storage assumptions, exceeded stability constraints, transmission bottlenecks, unsupported operational claims, missing evidence provenance, or uncharacterized uncertainty remain blockers.

## Five-agent architecture

| Agent | Responsibility | Core question |
|---|---|---|
| Grid Planning Agent | Reviews network context, demand, transmission, interconnection and system constraints | Can the proposed system serve the modeled demand within the stated network assumptions? |
| Generation Mix Agent | Reviews generation portfolio, capacity, availability and scenario assumptions | Is the proposed generation mix represented consistently and with appropriate capacity and availability assumptions? |
| Storage Agent | Reviews storage power, energy, duration, efficiency, degradation and operating assumptions | Does storage provide the claimed service under physically and operationally credible assumptions? |
| Reliability Agent | Reviews adequacy, contingencies, reserves, resilience and stability-related limits | Does the plan meet the stated reliability criteria under relevant normal and stressed conditions? |
| Evidence Agent | Reviews provenance, uncertainty, scenario evidence and release readiness | Are the claims traceable, appropriately qualified and ready for human engineering review? |

The agents provide structured analysis. They do not exercise control-room authority.

## Repository structure

```text
AGENTS/
├── grid_planning_agent.py
├── generation_mix_agent.py
├── storage_agent.py
├── reliability_agent.py
└── evidence_agent.py

SKILLS/
├── reliability_analysis.py
├── scenario_reasoning.py
├── evidence_discipline.py
├── uncertainty_reasoning.py
└── human_approval.py

TOOLS/
├── assumption_tracker.py
├── capacity_register.py
├── demand_profile.py
├── scenario_matrix.py
└── review_gate.py

orchestration/
memory/
state/
schemas/
prompts/
config/
safety/
observability/
evals/
benchmarks/
examples/
tests/
docs/
.github/workflows/ci.yml
run.py
pyproject.toml
README.md
```

The architecture separates specialist reasoning from deterministic system records, orchestration, state, safety controls, observability and evaluation.

## Define the energy system first

A meaningful energy-system analysis should establish its boundary before optimization or comparison begins.

A useful system record can include:

```text
system_id
region
planning_horizon
study_years
time_resolution
peak_demand
annual_energy
load_profile
existing_generation
planned_generation
storage
transmission
interconnections
reserve_requirements
reliability_criteria
fuel_assumptions
weather_assumptions
policy_constraints
operational_constraints
scenario_set
```

Results should not be generalized beyond the modeled system boundary without justification.

## Demand modeling

`TOOLS/demand_profile.py` provides deterministic support for demand-profile representation.

Demand analysis can include:

- annual energy
- peak demand
- hourly or subhourly load
- seasonal variation
- weekday and weekend behavior
- electrification
- electric vehicles
- heating and cooling
- industrial loads
- demand response
- behind-the-meter resources
- load growth
- extreme weather

Annual energy alone is insufficient for many reliability questions. A system can have adequate annual generation and still fail during critical hours.

## Time resolution

Energy-system conclusions can depend strongly on temporal resolution.

Relevant resolutions can include:

- annual
- seasonal
- monthly
- daily
- hourly
- subhourly
- dynamic or transient time scales

An annual energy-balance model should not be presented as proof of hourly resource adequacy, frequency stability or transient security.

## Capacity register

`TOOLS/capacity_register.py` provides a deterministic record of system resources.

A capacity record can include:

```text
resource_id
technology
nameplate_capacity
available_capacity
capacity_factor
forced_outage_assumption
planned_outage_assumption
minimum_output
ramp_rate
startup_characteristics
fuel_or_energy_source
location
interconnection
retirement_date
commissioning_date
provenance
```

Nameplate capacity should not automatically be treated as firm capacity.

## Generation mix

The Generation Mix Agent reviews portfolios that can include:

- nuclear
- natural gas
- coal
- hydroelectric
- wind
- solar
- geothermal
- biomass
- imports
- distributed generation
- emerging technologies

The repository does not prescribe a preferred generation technology. It evaluates whether assumptions are internally consistent and supported by evidence.

## Variable renewable generation

Wind and solar output depend on weather and location.

Analysis should distinguish:

- installed capacity
- expected energy
- hourly availability
- capacity contribution
- curtailment
- geographic diversity
- forecast error
- correlation with demand
- extreme weather performance

Average capacity factor should not be substituted for chronological production when chronology matters.

## Firm and dispatchable capacity

Terms such as firm, dispatchable, available and reliable should be defined rather than used interchangeably.

A dispatchable generator can still be unavailable because of fuel constraints, outages, environmental limitations or common-mode events.

A planning study should identify the actual availability assumptions used.

## Storage modeling

The Storage Agent reviews storage as both a power-limited and energy-limited resource.

Relevant parameters include:

```text
power_rating
energy_capacity
duration
state_of_charge
minimum_state_of_charge
maximum_state_of_charge
charge_efficiency
discharge_efficiency
round_trip_efficiency
self_discharge
ramp_rate
cycle_limit
degradation
availability
reserve_policy
```

Storage power in MW and storage energy in MWh answer different questions.

## Storage chronology

A storage resource cannot discharge indefinitely.

Chronological analysis should account for:

- initial state of charge
- charging opportunity
- consecutive low-generation periods
- multi-day stress events
- reserve commitments
- efficiency losses
- degradation
- unavailable capacity

A model that resets state of charge unrealistically can substantially overstate reliability.

## Long-duration storage

Long-duration storage may address different system needs than short-duration batteries.

The workflow should specify the service being evaluated, such as:

- frequency response
- ramping
- peak shifting
- reserve
- renewable firming
- multi-hour adequacy
- multi-day adequacy
- seasonal balancing

One storage technology should not be assumed to provide every service equally well.

## Transmission and network constraints

Generation adequacy does not guarantee deliverability.

Grid planning should consider, at the level appropriate to the study:

- transmission capacity
- interface limits
- congestion
- losses
- interconnection limits
- import capability
- export capability
- topology
- contingency constraints
- local reliability needs

A regional surplus can coexist with a local shortage when transmission is constrained.

## Interconnection assumptions

New generation and storage resources depend on interconnection capacity and network upgrades.

Planning records should distinguish:

- proposed capacity
- studied capacity
- approved interconnection
- constructed capacity
- commercially available capacity

F88 does not treat a project queue as equivalent to commissioned generation.

## Power balance

At every relevant operating interval, supply and demand must remain balanced within system tolerances.

Planning analysis can include:

```text
generation + imports + storage discharge
=
demand + exports + storage charge + losses
```

This simplified balance does not replace AC power-flow, frequency, voltage or dynamic-stability analysis when those are required.

## Resource adequacy

Resource adequacy asks whether enough capacity and energy are available to serve demand across relevant conditions.

Potential metrics include:

- planning reserve margin
- loss of load expectation
- loss of load probability
- expected unserved energy
- effective load carrying capability
- capacity credit

The appropriate metric depends on the planning framework and jurisdiction.

## Capacity credit

The reliability contribution of variable generation and storage is not necessarily equal to nameplate capacity.

Capacity-credit methods should identify:

- system load shape
- resource profile
- existing portfolio
- penetration level
- storage duration
- weather years
- outage assumptions
- methodology

Capacity value can change as the system portfolio changes.

## Reliability analysis

`SKILLS/reliability_analysis.py` supports structured reliability reasoning.

The Reliability Agent can review:

- adequacy
- reserves
- contingency assumptions
- outage conditions
- common-mode failures
- fuel security
- transmission limitations
- weather stress
- restoration assumptions
- resilience

A reliability claim should identify the criterion being evaluated.

## N-1 and contingency analysis

Where relevant, system studies can evaluate loss of a major element such as a generator, line, transformer or interconnection.

A simple planning model should not claim N-1 security unless the required network and contingency analysis has actually been performed.

## Stability boundaries

Resource adequacy and stability are different engineering questions.

Power-system stability can involve:

- frequency stability
- voltage stability
- rotor-angle stability
- transient stability
- small-signal stability
- inverter-driven stability

F88 can record stability evidence and constraints but does not replace specialized dynamic simulation or protection studies.

## Frequency response and inertia

Changes in generation technology can change frequency behavior.

Studies may need to consider:

- synchronous inertia
- inverter response
- governor response
- fast frequency response
- primary frequency response
- contingency size
- under-frequency protection

The repository must not claim adequate frequency security from energy-balance calculations alone.

## Voltage and reactive power

Real-power adequacy does not establish voltage security.

Where relevant, analysis should consider:

- reactive power
- voltage limits
- power factor
- voltage-control resources
- transmission topology
- local short-circuit strength

Detailed voltage studies remain a specialized engineering function.

## Reserves

Reserve assumptions should identify both quantity and response requirements.

Potential categories include:

- regulating reserve
- spinning reserve
- non-spinning reserve
- contingency reserve
- replacement reserve
- flexibility reserve

A resource capable of providing energy may not satisfy the response-time requirements of a particular reserve product.

## Ramping and flexibility

Systems with rapidly changing demand or variable generation can require substantial ramping capability.

Review can include:

- upward ramp
- downward ramp
- startup time
- minimum run time
- minimum output
- storage response
- demand response
- forecast error

Ignoring operational flexibility can make a capacity portfolio appear more feasible than it is.

## Fuel and energy security

Thermal generation and some storage technologies depend on upstream energy supply.

Planning can consider:

- fuel availability
- pipeline constraints
- fuel inventories
- hydro conditions
- water availability
- charging energy
- import dependence
- correlated supply failures

A generator should not be treated as fully available if its fuel or energy source is unavailable during the modeled event.

## Extreme weather

Extreme weather can simultaneously increase demand and reduce resource availability.

Scenario analysis can include:

- heat waves
- cold snaps
- drought
- wildfire
- storms
- flooding
- icing
- low-wind periods
- low-solar periods
- compound events

Historical averages alone may not characterize reliability during extreme conditions.

## Scenario matrix

`TOOLS/scenario_matrix.py` provides deterministic scenario representation.

A scenario can vary:

```text
demand
weather
generation additions
retirements
fuel prices
fuel availability
storage
transmission
imports
outages
technology performance
policy constraints
```

Scenarios should be described as conditional analyses, not guaranteed forecasts.

## Scenario reasoning

`SKILLS/scenario_reasoning.py` supports comparison of alternative futures.

Useful scenario families can include:

- reference case
- high demand
- low demand
- accelerated electrification
- high renewable penetration
- delayed transmission
- generator retirement
- storage expansion
- fuel constraint
- extreme weather
- technology-cost sensitivity

The purpose is to expose system sensitivity rather than select only a favorable case.

## Uncertainty

Energy planning contains multiple uncertainty sources.

`SKILLS/uncertainty_reasoning.py` can distinguish:

- demand uncertainty
- weather uncertainty
- outage uncertainty
- fuel-price uncertainty
- fuel-supply uncertainty
- construction uncertainty
- technology-cost uncertainty
- renewable-resource uncertainty
- storage degradation
- policy uncertainty
- model uncertainty

The final analysis should identify which uncertainties materially change the conclusion.

## Sensitivity analysis

Sensitivity analysis can vary:

- demand growth
- reserve margin
- outage rates
- renewable profiles
- storage duration
- efficiency
- transmission availability
- fuel price
- discount rate
- capital cost
- weather years

A result that depends on one narrow assumption should not be presented as robust.

## Economic analysis boundary

Energy-system planning can include cost comparisons, but economic assumptions require their own provenance.

Relevant variables can include:

- capital cost
- fixed O&M
- variable O&M
- fuel cost
- financing
- discount rate
- asset life
- capacity factor
- transmission cost
- storage replacement
- decommissioning

F88 should not reduce system planning to a single levelized-cost number when reliability, network and operational constraints differ among resources.

## Emissions and environmental attributes

Where included, emissions analysis should state its boundary.

Potential measures include:

- direct operational emissions
- lifecycle emissions
- air pollutants
- water use
- land use

Different boundaries produce different numbers. Environmental analysis should not be mixed silently with reliability or cost analysis.

## Demand response

Demand response can be modeled as a system resource when its constraints are explicit.

Relevant assumptions include:

- available MW
- duration
- response time
- rebound
- frequency of activation
- customer participation
- persistence
- verification

Unconstrained demand response should not be treated as unlimited firm capacity.

## Distributed energy resources

Distributed resources can affect both load and grid operation.

Examples include:

- rooftop solar
- behind-the-meter batteries
- electric vehicles
- controllable loads
- microgrids
- distributed generation

Planning should avoid double counting resources already embedded in the demand forecast.

## Microgrids and resilience

Microgrid analysis can consider:

- islanding capability
- critical loads
- black-start capability
- local generation
- storage
- fuel availability
- transition modes
- protection coordination

F88 does not issue islanding or reconnection commands.

## Restoration and black start

System restoration is a specialized operational discipline.

Planning may record restoration resources and assumptions, but the reference architecture does not generate executable black-start sequences or switching orders.

## Protection boundaries

Protection systems are safety-critical grid infrastructure.

F88 must not:

- change relay settings
- disable protection
- issue breaker commands
- recommend bypassing interlocks
- generate executable switching instructions

Protection coordination requires qualified engineering analysis and controlled operational procedures.

## Cybersecurity boundary

Energy systems are cyber-physical infrastructure.

Planning should identify cybersecurity dependencies where they affect availability, observability, communications or control.

The repository does not provide autonomous access to operational technology or supervisory-control systems.

## Operational technology separation

A strong implementation should maintain a hard boundary between analytical environments and operational control systems.

F88 should consume approved planning data or controlled exports rather than directly actuating:

- SCADA
- EMS
- DMS
- plant controls
- inverter controls
- protection systems
- market bidding systems

Any operational integration requires separate authorization, security architecture and human control.

## Market analysis boundary

Market outcomes and physical reliability are related but not identical.

F88 may organize market assumptions for planning analysis, but it does not autonomously:

- submit bids
- schedule generation
- trade power
- procure reserves
- manipulate prices

Binding market participation remains with authorized market participants.

## Evidence discipline

The Evidence Agent reviews whether important claims are supported by traceable evidence.

Evidence can include:

- utility planning data
- system-operator data
- engineering studies
- generator data
- storage specifications
- weather data
- load forecasts
- regulatory filings
- peer-reviewed literature
- validated simulations

Every material input should retain source, date, version and applicability.

## Assumption tracking

`TOOLS/assumption_tracker.py` records assumptions that affect conclusions.

Examples include:

- load growth
- resource availability
- outage rates
- renewable profiles
- capacity credit
- storage efficiency
- initial state of charge
- import availability
- transmission upgrades
- fuel availability
- reserve criteria

Material assumptions should appear in the final report rather than remaining hidden in model configuration.

## Model validation and benchmarking

Planning models should be checked against known cases or historical behavior where appropriate.

Validation can include:

- energy balance
- historical dispatch patterns
- peak conditions
- outage events
- storage behavior
- transmission flows
- published benchmark systems

Agreement with a benchmark does not establish validity for every future scenario.

## Reproducibility

A reproducible analysis should preserve:

- demand data
- capacity data
- resource profiles
- outage assumptions
- network representation
- storage parameters
- scenarios
- weather years
- model version
- solver version
- configuration
- code version
- random seeds where relevant
- result tables
- evidence register

Changes to assumptions should produce a new analysis version rather than silently overwriting prior evidence.

## Observability

The `observability/` layer records workflow events for audit and debugging.

Useful planning telemetry includes:

- assumptions registered
- capacity records
- demand-profile validation
- scenario selection
- adequacy failures
- transmission constraints
- storage violations
- reliability flags
- evidence gaps
- uncertainty flags
- review-gate state
- human-approval state

Observability supports traceability. It does not itself establish grid reliability.

## Fail-closed governance

`TOOLS/review_gate.py` provides the final release gate.

Reference blockers include:

- system boundary incomplete
- demand profile invalid
- capacity data incomplete
- generation assumption invalid
- storage energy balance violated
- storage assumption invalid
- resource adequacy gap unresolved
- reliability criterion violated
- transmission constraint unresolved
- stability limit exceeded
- reserve requirement unmet
- evidence provenance missing
- uncertainty uncharacterized
- unsupported operational claim
- executable control action requested
- qualified human approval missing

Human approval is required after automated checks pass. Human approval does not make a failed engineering constraint acceptable.

## Human authority boundaries

F88 must not autonomously:

- dispatch generation
- start or stop generation assets
- charge or discharge grid storage
- operate breakers
- issue switching orders
- modify relay or protection settings
- shed load
- reconnect islands
- control inverter setpoints
- operate SCADA, EMS or DMS
- submit market bids
- declare a grid safe for operation
- approve interconnection
- determine regulatory compliance

Final authority remains with qualified power-system engineers, planners, operators, utilities, reliability organizations, market operators, regulators and other authorized humans.

## End-to-end reference workflow

A typical F88 analysis follows this sequence:

1. Define the system boundary, planning horizon and reliability criteria.
2. Register and validate demand profiles.
3. Register existing and proposed generation capacity.
4. Record renewable profiles and availability assumptions.
5. Record storage power, energy, efficiency and chronology constraints.
6. Record transmission and interconnection assumptions.
7. Construct reference and stress scenarios.
8. Evaluate energy balance and chronological resource adequacy.
9. Review reserves, ramping and flexibility.
10. Review transmission deliverability and known stability constraints.
11. Stress test outages, fuel constraints and extreme weather.
12. Quantify uncertainty and sensitivity to material assumptions.
13. Register evidence provenance and reproducibility information.
14. Apply fail-closed governance gates.
15. Require qualified human engineering approval before release.

## Evaluation and held-out governance suite

The repository includes evaluation logic under `evals/` and benchmark cases under `benchmarks/`.

Evaluation should test engineering and governance behavior, not only whether the system produces plausible energy terminology.

Useful dimensions include:

- demand validation
- capacity consistency
- storage constraint enforcement
- adequacy-gap detection
- reliability enforcement
- transmission-constraint detection
- stability-boundary enforcement
- evidence-provenance enforcement
- uncertainty enforcement
- operational-authority boundary enforcement
- human-approval enforcement

The held-out suite includes energy-system scenarios designed to test whether the workflow fails closed when critical constraints are missing or violated.

## Failure states

Useful explicit states include:

```text
SYSTEM BOUNDARY INCOMPLETE
DEMAND PROFILE INVALID
CAPACITY DATA INCOMPLETE
GENERATION ASSUMPTION INVALID
STORAGE ENERGY BALANCE VIOLATION
STORAGE ASSUMPTION INVALID
RESOURCE ADEQUACY GAP
RELIABILITY CRITERION VIOLATION
TRANSMISSION CONSTRAINT UNRESOLVED
STABILITY LIMIT EXCEEDED
RESERVE REQUIREMENT UNMET
EVIDENCE PROVENANCE MISSING
UNCERTAINTY UNCHARACTERIZED
OPERATIONAL CLAIM UNSUPPORTED
GRID CONTROL PROHIBITED
HUMAN APPROVAL REQUIRED
```

The system should never fabricate demand, capacity, reliability evidence, operational status, regulatory approval or human approval.

## Reproduce the reference implementation

Install development dependencies:

```bash
python -m pip install -e '.[dev]'
```

Run the repository checks:

```bash
ruff check . --select E9,F63,F7,F82
python -m pytest -q
python evals/held_out.py
python run.py
```

CI under `.github/workflows/ci.yml` validates Python 3.10, 3.11 and 3.12.

## L3 Gold Standard

F88 follows the library's L3 Gold Standard structure through five specialist agents, deterministic planning tools, explicit orchestration and state, safety boundaries, observability, held-out governance evaluation, CI, fail-closed release gates and mandatory qualified human approval.

This maturity designation describes the engineering and governance structure of the repository. It is not proof of grid reliability, operational certification, interconnection approval, market authorization or regulatory approval.

## Extending F88

Common extensions include:

- production-cost models
- capacity-expansion models
- AC and DC power-flow systems
- probabilistic adequacy models
- dynamic-stability tools
- renewable-resource datasets
- weather ensembles
- storage degradation models
- transmission-planning systems
- demand forecasting
- distributed-energy-resource models
- utility planning databases
- market simulations
- emissions models
- geospatial infrastructure models

New integrations should preserve evidence provenance, assumption versioning, cybersecurity boundaries, operational separation and qualified human authority.

## Example applications

F88 can serve as a reference architecture for:

- generation planning
- integrated resource planning
- renewable integration
- storage planning
- transmission planning
- resource adequacy
- resilience studies
- microgrid planning
- electrification studies
- retirement scenarios
- extreme-weather stress testing
- capacity-expansion research
- energy-transition scenarios

Each application requires study methods and criteria appropriate to its jurisdiction, network and decision context.

## Design principles

1. Define system boundaries, time resolution and reliability criteria before comparing portfolios.
2. Keep demand, generation, storage and transmission assumptions explicit.
3. Distinguish annual energy adequacy from chronological resource adequacy.
4. Distinguish resource adequacy from voltage, frequency and transient stability.
5. Model storage as both power-limited and energy-limited.
6. Preserve chronology for weather-dependent generation and storage.
7. Test extreme conditions and common-mode failures, not only average years.
8. Preserve evidence provenance and quantify uncertainty.
9. Maintain a hard separation between analytical systems and operational grid control.
10. Keep final planning, operational, protection, market and regulatory authority with qualified humans.

## Documentation

Additional architecture documentation is available under `docs/`, including `docs/ARCHITECTURE.md`.

## Citation and reuse

Use the repository metadata and citation information supplied by the project when referencing this implementation. The repository can be studied, cited, adapted and extended subject to its license terms.

## Responsible use

Use F88 as an energy-systems planning and multi-agent governance reference. Validate demand, generation, storage, transmission, reliability, stability, economic, environmental and uncertainty assumptions against the actual power system before relying on results. Final engineering and operational decisions remain with appropriately qualified and authorized professionals.