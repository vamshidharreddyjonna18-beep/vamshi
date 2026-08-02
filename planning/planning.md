# Project Planning

## Project Name
Shadow AI Privacy Auditor

## Problem
Employees and students may paste personal information, credentials, financial data, or internal technical details into unapproved AI tools. This can create privacy, security, and compliance risks.

## Target Users
- Employees using generative AI
- Developers
- Security and privacy teams
- Students and researchers
- Small organizations without a full data-loss-prevention platform

## Proposed Solution
A browser-based Streamlit application that scans text before it is shared with an AI tool. The application detects supported sensitive-data categories, explains why they are risky, and produces a safely redacted version.

## MVP Features
- Text input
- Rule-based detection
- Redaction preview
- Risk score
- Detection details
- Downloadable sanitized text
- Safe examples that remain unchanged
- Automated tests

## Detection Categories
- Email addresses
- Phone numbers
- Credit-card numbers
- IPv4 addresses
- Aadhaar numbers
- AWS access keys
- API keys
- Passwords
- JWT tokens

## Detection Strategy
The app uses regular expressions for pattern detection. Credit-card candidates are checked using the Luhn algorithm. IPv4 candidates are validated to ensure each section is between 0 and 255. Overlapping detections are removed before redaction.

## Privacy Approach
The app does not require an external AI API. Detection runs inside the Streamlit application process. Public demonstrations should use fictional data only.

## Out of Scope
- Production-grade compliance certification
- Image scanning
- Automatic blocking of AI websites
- Perfect contextual understanding
- Storage of user submissions
- Enterprise policy management

## Success Criteria
- Working Streamlit deployment
- At least eight detection categories
- At least ten automated tests
- Risky examples are redacted
- Safe examples remain unchanged
- Documentation is complete
- Five-minute walkthrough video is submitted

## Development Plan
1. Set up the Streamlit project.
2. Build the detection and redaction engine.
3. Add validation and overlap handling.
4. Build the user interface.
5. Add automated tests.
6. Complete documentation.
7. Deploy to Streamlit Community Cloud.
8. Record the walkthrough video.
