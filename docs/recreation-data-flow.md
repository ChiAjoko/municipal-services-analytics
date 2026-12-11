# Recreation Data Flow

This proposed workflow shows how recreation session records are checked
before they contribute to the attendance-based fill rate. It supports
[FR-01 and FR-02 in the business requirements](business-requirements.md).

| Step | What happens | Next step |
| --- | --- | --- |
| 1. Import | Import the recreation session records. | Validate the records. |
| 2. Validate | Check for duplicate session IDs and missing required fields. | Send affected rows to Step 3 and valid rows to Step 4. |
| 3. Hold and correct | Log why each affected row was held. Correct and resubmit the rows. | Return to Step 2. |
| 4. Load | Load valid records for reporting. | Include them in the fill-rate calculation. |
```
