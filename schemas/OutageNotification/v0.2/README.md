> **Files** — [attributes.yaml](https://india-energy-stack.github.io/ies-accelerator/schemas/OutageNotification/v0.2/attributes.yaml) · [schema.json](https://india-energy-stack.github.io/ies-accelerator/schemas/OutageNotification/v0.2/schema.json) · [context.jsonld](https://india-energy-stack.github.io/ies-accelerator/schemas/OutageNotification/v0.2/context.jsonld) · [vocab.jsonld](https://india-energy-stack.github.io/ies-accelerator/schemas/OutageNotification/v0.2/vocab.jsonld) · [examples/](https://github.com/India-Energy-Stack/ies-accelerator/tree/main/schemas/OutageNotification/v0.2/examples)

# Outage Notification Schema — NFMS Paired Alarm/Event (v0.2)

Machine-readable schema for the record a distribution licensee (DISCOM) sends to the **National Feeder Monitoring System (NFMS)** when a feeder outage is over. One record carries **both the outage event and its restoration event**, so NFMS does not have to match an OFF with an ON.

Source: **NFMS Paired Alarm/Event API Integration Document v1.2** (June 2026). Field names and code values are those of the NFMS API, unchanged, so a valid payload can be sent to NFMS as it is.

## Overview

| Question | Fields |
|---|---|
| Which transaction is this? | `transactionId` |
| Which feeder and meter? | `discomCode`, `fdrCode`, `fdrName`, `mfmNmbr`, `mtrNmbr` |
| Which system detected it? | `sourceSystem`, `sourceType` |
| Was it planned? | `outageType` |
| When did supply go, and what signalled it? | `outage_eventDateTime`, `outage_eventCode1` |
| When did supply return, and what signalled it? | `restore_eventDateTime`, `restore_eventCode1` |

**Relation to v0.1.** [v0.1](../v0.1/README.md) is a different record: the outage notice a DISCOM publishes to consumers and outage maps. v0.2 is the completed-outage record a DISCOM sends to NFMS. v0.2 does not replace v0.1.

## Rules for using the Paired Alarm API

1. **Close running outages first**, through the existing Alarm API. The NFMS Supply Interruption Report lists them.
2. **Use one API only**: either the existing Alarm API or the Paired Alarm API, never both at once.
3. **Use only the allowed event codes:**

   | Outage code | Restoration code | RTDAS / SCADA | AMR / AMI |
   |---|---|---|---|
   | `OFF` | `ON` | Allowed | Allowed |
   | `OPEN` | `CLOSE` | Allowed | Allowed |
   | `LAST GASP` | `FIRST BREATH` | **Not allowed** | Allowed |

   `OPEN` means the circuit breaker is open, so supply is **off**.
4. **Send outages before Block Load.** All outages of a day must reach NFMS before that day's Block Load data. If an outage starts on Day 1 and ends on Day 2, hold Day 1's Block Load data until the pair has been sent.

## How the schema applies the NFMS document

- `mtrNmbr` is required for AMR/AMI only. The NFMS field table marks it mandatory, but the NFMS samples for RTDAS omit it.
- `mfmNmbr` is optional. Whether a feeder needs it depends on the NFMS master data.
- `sourceSystem` has no length limit. The field table says 5 characters, but an NFMS sample sends 33.
- `sourceType` accepts `RTDAS`, `SCADA`, `AMR` and `AMI`. Send it always: the checks on meter number and event codes depend on it.
- Event times have no UTC offset and are read as Indian Standard Time.
- The sender must check two things the schema cannot: the restoration is not earlier than the outage, and both codes belong to the same pair.

## Response

NFMS returns the `transactionId` with a separate result for each half of the pair. Check both `outage_statusCode` and `restore_statusCode`.

```json
{
  "transactionId": "TPDDL-KGlEEpzARQ",
  "outage_statusDateTime": "2026-03-15T11:15:16+05:30",
  "outage_statusCode": "Success",
  "outage_Message": "Data received successfully and sent to NFMS for processing.",
  "outage_Detail": "Data consumed successfully through Paired API. ",
  "restore_statusDateTime": "2026-03-15T11:40:06+05:30",
  "restore_statusCode": "Success",
  "restore_Message": "Data received successfully and sent to NFMS for processing.",
  "restore_Detail": "Data consumed successfully through Paired API. "
}
```

## Files

| File | Description |
|------|-------------|
| [`attributes.yaml`](./attributes.yaml) | Source of truth for all fields, types and rules. |
| [`schema.json`](./schema.json) | JSON Schema (Draft 2020-12) to validate payloads. |
| [`context.jsonld`](./context.jsonld) | JSON-LD context mapping fields to `ies:` terms. |
| [`vocab.jsonld`](./vocab.jsonld) | JSON-LD vocabulary of classes and properties. |
| [`examples/rtdas_without_meter.json`](./examples/rtdas_without_meter.json) | RTDAS outage across midnight, no meter number. |
| [`examples/rtdas_with_meter.json`](./examples/rtdas_with_meter.json) | RTDAS outage with `mfmNmbr`. |
| [`examples/amr_with_meter.json`](./examples/amr_with_meter.json) | AMR outage with `mtrNmbr`. |

`schema.json`, `context.jsonld` and `vocab.jsonld` are compiled from `attributes.yaml`; do not edit them by hand. From the repo root:

```bash
python3 scripts/generate_schema_permissive.py schemas/OutageNotification/v0.2
python3 scripts/validate_schema.py schemas/OutageNotification/v0.2/schema.json schemas/OutageNotification/v0.2/examples
```


---

<!-- FIELD-TABLE:START — auto-generated by scripts/generate_field_tables.py from schema.json; do not edit by hand -->
## Field reference

_Auto-generated from `schema.json`. A field name in **bold** with a trailing **\*** is required; all others are optional. **Type** shows units for QuantitativeValue models. Where a field is derived from a standard, its description begins with **Based on** and the standard reference (from the field's `x-standard` annotation). One table per object._

### OutageNotification Payload (NFMS Paired Alarm)

| Field | Type | Description |
|----|-------|-----------------|
| **`transactionId`** \* | text | Unique identifier of this transaction, generated by the DISCOM. NFMS returns the same value in its response. |
| **`discomCode`** \* | text | Predefined NFMS code of the DISCOM, e.g. HPSEBL, TPDDL, KPDCL. |
| **`fdrCode`** \* | text | Unique code of the feeder, as held in the NFMS master data. |
| `fdrName` | text | Name of the feeder. |
| `mfmNmbr` | text | Multi-Function Meter (MFM) serial number, for RTDAS/SCADA feeders. Needed or not depending on the NFMS master data for that feeder. |
| `mtrNmbr` | text | Meter serial number, for AMR/AMI feeders. Required when `sourceType` is AMR or AMI. |
| `sourceSystem` | text | Name of the FMS (feeder monitoring system) or HES (head-end system) that supplied the events, e.g. Genus. |
| `sourceType` | `RTDAS` / `SCADA` / `AMR` / `AMI` | Type of source that detected the events. RTDAS and SCADA go to the RTDAS/SCADA endpoint; AMR and AMI go to the AMR/AMI endpoint. |
| **`outageType`** \* | `PLANNED` / `UNPLANNED` | Whether the outage was planned or unplanned. |
| **`outage_eventDateTime`** \* | text | Date and time the outage started, as YYYY-MM-DDThh:mm:ss in Indian Standard Time, with no UTC offset. |
| **`outage_eventCode1`** \* | `OFF` / `OPEN` / `LAST GASP` | Event code that opened the outage. LAST GASP is allowed for AMR/AMI only. |
| **`restore_eventDateTime`** \* | text | Date and time supply was restored, as YYYY-MM-DDThh:mm:ss in Indian Standard Time, with no UTC offset. Must not be earlier than `outage_eventDateTime`. |
| **`restore_eventCode1`** \* | `ON` / `CLOSE` / `FIRST BREATH` | Event code that closed the outage. FIRST BREATH is allowed for AMR/AMI only. Use the partner of the outage code: OFF with ON, OPEN with CLOSE, LAST GASP with FIRST BREATH. |

### PairedAlarmResponse

| Field | Type | Description |
|----|-------|-----------------|
| **`transactionId`** \* | text | The `transactionId` sent in the request. |
| `outage_statusDateTime` | text | Timestamp for the outage half. In the published samples it repeats the outage event time, not the time of receipt. |
| `outage_statusCode` | text | Result for the outage half. The documented value is Success. |
| `outage_Message` | text | Short result message for the outage half. |
| `outage_Detail` | text | Further detail for the outage half. |
| `restore_statusDateTime` | text | Timestamp for the restoration half. In the published samples it repeats the restoration event time, not the time of receipt. |
| `restore_statusCode` | text | Result for the restoration half. The documented value is Success. |
| `restore_Message` | text | Short result message for the restoration half. |
| `restore_Detail` | text | Further detail for the restoration half. |

<!-- FIELD-TABLE:END -->
