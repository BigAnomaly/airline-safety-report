[Airline Safety Report](https://apify.com/ryanclinton/airline-safety-report?fpr=data)

# Airline Safety Report

Generate a comprehensive airline and aviation safety intelligence report by querying 8 data sources in parallel. The actor runs four scoring models -- airline safety defects, route weather risk, sanctions exposure, and maintenance compliance -- to produce a composite risk score with actionable recommendations for airlines, aircraft types, or specific routes.

## Features

- Analyzes safety recalls and critical defects using NHTSA-pattern data, flagging fire, engine, structural fatigue, and other safety-critical concerns
- Detects Federal Register airworthiness directives (ADs) including emergency ADs and mandatory inspections
- Evaluates route weather risk from NOAA alerts (thunderstorms, turbulence, wind shear, icing) and FEMA disaster declarations
- Screens airlines against OFAC and OpenSanctions for sanctions exposure, including corporate registrations in high-risk jurisdictions
- Scores maintenance compliance burden based on AD volume, emergency directives, and safety service bulletins
- Produces a composite score with verdicts from LOW_RISK to CRITICAL

## Use Cases

- **Aviation safety analysts**: Evaluate the safety profile of specific aircraft types or airlines by aggregating recall data, airworthiness directives, and weather risk
- **Airline operations teams**: Assess route-specific weather and disaster risk before scheduling flights through affected regions
- **Insurance underwriters**: Screen airlines for sanctions exposure and maintenance compliance gaps before writing aviation liability policies
- **Aircraft lessors**: Evaluate the safety and compliance track record of a lessee airline before placing an aircraft
- **Regulatory researchers**: Monitor the volume and severity of airworthiness directives and emergency actions for specific manufacturers or operators

## How to Use

1. Click **Try for free** on this page
2. Enter your query -- an airline name, aircraft type, or route (e.g., "Boeing 737 MAX", "United Airlines", "JFK to LAX")
3. Optionally specify a specific airline name or route for more targeted analysis
4. Click **Start** and wait for the run to finish
5. Download results from the **Dataset** tab in JSON, CSV, or Excel

## Input Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| query | string | Yes | Airline name, aircraft type, or route to analyze (e.g., "Boeing 737 MAX", "United Airlines", "JFK to LAX") |
| airline | string | No | Specific airline name for targeted sanctions and corporate screening (e.g., "Delta Air Lines") |
| route | string | No | Route or region for weather and disaster analysis (e.g., "Miami to New York") |

## Output Example

```
{
  "entity": "Boeing 737 MAX",
  "compositeScore": 48,
  "verdict": "ELEVATED",
  "airlineSafety": {
    "score": 55,
    "safetyRecalls": 8,
    "criticalDefects": 4,
    "regulatoryActions": 5,
    "riskLevel": "WATCH",
    "signals": [
      "4 critical safety defects — fire/structural/engine concerns",
      "8 safety recalls — elevated maintenance burden",
      "5 regulatory airworthiness actions"
    ]
  },
  "routeWeather": {
    "score": 20,
    "severeAlerts": 2,
    "disasterCount": 0,
    "flightImpact": 4,
    "riskLevel": "VFR"
  },
  "sanctionsExposure": {
    "score": 0,
    "ofacHits": 0,
    "opensanHits": 0,
    "corporateFlags": 0,
    "riskLevel": "CLEAR"
  },
  "maintenanceCompliance": {
    "score": 62,
    "adCount": 6,
    "safetyBulletins": 5,
    "complianceLevel": "NON_COMPLIANT",
    "signals": [
      "2 emergency ADs — immediate maintenance action required",
      "3 mandatory/repetitive inspections — high maintenance burden"
    ]
  },
  "allSignals": ["4 critical safety defects — fire/structural/engine concerns"],
  "recommendations": [
    "Multiple critical defects — enhanced inspection program recommended",
    "Critical maintenance compliance gaps — immediate AD compliance audit"
  ],
  "query": "Boeing 737 MAX",
  "generatedAt": "2026-03-13T14:30:00.000Z"
}
```

## Scoring Model

The composite score is a weighted average of four risk dimensions:

**Airline Safety** (30% weight) -- Analyzes safety recalls for critical defects involving fire, fuel, engine, structural fatigue, hydraulics, landing gear, and other safety-critical components (up to 35 points). Detects regulatory airworthiness actions and emergency ADs from the Federal Register (up to 30 points). Incorporates Data.gov incident datasets (up to 20 points) and pattern severity when critical defects correlate with emergency ADs (up to 15 points). Risk levels: EXCELLENT, GOOD, WATCH, CONCERN, CRITICAL.

**Route Weather** (20% weight) -- Scores NOAA aviation weather threats including thunderstorms, turbulence, wind shear, icing, volcanic ash, and more (up to 40 points). Evaluates FEMA disaster impacts on airport infrastructure (up to 30 points) and estimates flight delay/cancellation probability (up to 30 points). Risk levels: CLEAR, VFR, MARGINAL, IFR, GROUNDED.

**Sanctions Exposure** (20% weight) -- Screens against OFAC SDN lists (up to 40 points), OpenSanctions multi-list databases (up to 30 points), and corporate registrations in high-risk jurisdictions including Iran, North Korea, Syria, Cuba, Russia, and others (up to 30 points). Risk levels: CLEAR, LOW, MEDIUM, HIGH, BLOCKED.

**Maintenance Compliance** (30% weight) -- Measures airworthiness directive compliance burden from emergency ADs and mandatory inspections (up to 40 points), safety service bulletins requiring corrective action (up to 30 points), maintenance-related Data.gov datasets (up to 15 points), and compliance gap patterns (up to 15 points). Compliance levels: EXEMPLARY, COMPLIANT, GAPS_FOUND, NON_COMPLIANT, CRITICAL.

Composite scores of 80+ receive a CRITICAL verdict. Scores 60-79 are HIGH_RISK. Scores 40-59 are ELEVATED. Scores 20-39 are ACCEPTABLE. Below 20 is LOW_RISK.

## How Much Does It Cost?

Each run costs approximately $0.10 in platform credits. On the Apify Free plan, you can run roughly 50 reports per month. The actor calls 8 sub-actors in parallel, so runs typically complete in under 60 seconds.

## Programmatic Access

### Python

```
from apify_client import ApifyClient
client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("ryanclinton/airline-safety-report").call(run_input={
    "query": "Boeing 737 MAX",
    "airline": "United Airlines",
    "route": "Chicago to Denver"
})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

### JavaScript

```
import { ApifyClient } from "apify-client";
const client = new ApifyClient({ token: "YOUR_API_TOKEN" });
const run = await client.actor("ryanclinton/airline-safety-report").call({
    query: "Boeing 737 MAX",
    airline: "United Airlines",
    route: "Chicago to Denver"
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

## FAQ

**What are airworthiness directives (ADs)?**
ADs are legally enforceable regulations issued by the FAA when an unsafe condition is found in an aircraft, engine, or propeller. Emergency ADs require immediate action. This actor detects and counts ADs from the Federal Register for the queried aircraft or airline.

**Can I analyze a specific flight route?**
Yes. Enter a route like "Miami to New York" in the route field to get weather and disaster risk along that corridor. The actor will query NOAA and FEMA for alerts affecting the route region.

**Does this replace an aviation safety audit?**
No. This actor aggregates publicly available data to provide a rapid risk screening. It is designed to supplement -- not replace -- professional safety audits, IOSA inspections, or regulatory oversight.

**How current is the weather data?**
Weather alerts are fetched in real time from NOAA at the time of each run. FEMA disaster declarations include historical data to assess regional disaster exposure patterns.

## Integrations

Use this actor with:

- [Zapier](https://apify.com/integrations/zapier) for automated workflows
- [Make](https://apify.com/integrations/make) for complex automations
- [Google Sheets](https://apify.com/integrations/google-sheets) for spreadsheet export
- The [Apify API](https://docs.apify.com/api/v2) for programmatic access