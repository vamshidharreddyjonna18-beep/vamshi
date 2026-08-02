# Architecture Overview

## System Summary
Shadow AI Privacy Auditor is a Streamlit application that scans text for sensitive information before the text is shared with an AI tool.

## Components

### Streamlit Interface
Implemented in `src/app.py`.

Responsibilities:
- Accept text
- Trigger scanning
- Display risk metrics
- Show detection details
- Compare original and redacted text
- Download sanitized output

### Detection Engine
Implemented in `src/detector.py`.

Each detector contains:
- Category
- Regular-expression pattern
- Confidence level
- Replacement label
- Risk explanation
- Optional validator

### Validation Layer
Credit-card candidates are checked using the Luhn algorithm. IPv4 candidates are validated so each number is between 0 and 255.

### Redaction Engine
Detections are applied from right to left. This prevents earlier replacements from shifting the positions of later findings.

### Test Suite
Implemented in `src/test_detector.py`.

The tests include:
- Positive detection cases
- Invalid candidate rejection
- Redaction verification
- Multiple detections
- Safe examples that remain unchanged

## End-to-End Flow
1. User enters text.
2. The interface calls `audit_text`.
3. Each detector scans the text.
4. Optional validators reject invalid candidates.
5. Overlapping results are removed.
6. A risk score is calculated.
7. Sensitive values are replaced.
8. Results are displayed and can be downloaded.

## Privacy Design
No external AI API is required. The application does not intentionally store submitted text. However, a hosted Streamlit server still processes the input, so users should use fictional data in public demos.

## Limitations
- Regex cannot understand every context.
- Obfuscated secrets may be missed.
- Some phone numbers or IDs may be false positives.
- Confidential project names need organization-specific rules.
- The application scans text only.
- This project is not a replacement for an enterprise DLP system.

## Future Improvements
- Configurable custom detectors
- File upload scanning
- Organization-specific keyword lists
- Browser extension
- Local named-entity recognition
- Severity configuration
- Privacy-safe audit analytics
