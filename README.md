# Embedded Systems Internship – Task 04
## Document Prototype: Simulated Sensor Monitoring System

### Project Overview
This project documents a conceptual prototype for a simulated sensor monitoring system using fictional practice data.

### Project Structure
- `Input/` – Supplied practice dataset, mock input, data dictionary and validation template.
- `Prototype_Documentation/` – Prototype design document and conceptual virtual wiring diagram.
- `Output/` – Prototype validation results.
- `Evidence/` – Screenshots of the three validation cases.

### Original-to-Output Workflow
`practice-data(3).csv` → Input Reading → Data Validation → Threshold Evaluation → State Classification → Monitoring Results

### Validation Summary

| Test ID | Test Case | Expected Result | Observed Result |
|---|---|---|---|
| T01 | Normal input | NORMAL | NORMAL |
| T02 | Missing value | INVALID | INVALID |
| T03 | Unsupported sensor | INVALID | INVALID |

All three cases passed the documented manual validation checks.

### Assumptions and Limitations
- Uses fictional practice data only.
- Threshold comparison is a proposed prototype rule.
- No physical sensors or controller hardware were deployed.
- No electrical connections or pin assignments were tested.
- Physical measurement units are not specified in the supplied data dictionary.

### Conclusion
The prototype documentation demonstrates the conceptual sensor monitoring architecture, virtual data flow, validation approach, and system limitations without physical hardware deployment.
