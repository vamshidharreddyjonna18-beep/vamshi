# Project Reflection

## What I Built
I built a Streamlit application that identifies sensitive information before users share text with an AI assistant. The app detects common personal data, credentials, and technical secrets, then creates a redacted version.

## Why I Chose This Approach
I chose Python and Streamlit because they allowed me to build and deploy a working application within the hackathon deadline. I used transparent rule-based detection so users can understand how findings are produced.

## Main Tradeoff
The main tradeoff was simplicity versus contextual accuracy. Regular expressions are fast, explainable, and do not require sending private text to another AI service. However, they cannot identify every context-dependent secret.

## What Worked Well
- Clear separation between UI and detection logic
- Immediate redaction preview
- Multiple detection categories
- Luhn validation for payment cards
- IPv4 validation
- Automated tests
- Safe examples remain unchanged
- No external API key is required

## Challenges
The main challenge was reducing false positives. Long numeric strings can look like payment cards, and ordinary technical text can resemble credentials. I used validation and documented the remaining limitations.

## How I Used AI
I used AI as a development assistant for:
- Understanding the problem
- Planning the architecture
- Reviewing code
- Generating test ideas
- Improving documentation
- Explaining deployment steps

I reviewed and tested suggestions before including them.

## What I Would Improve Next
- Custom company-specific detectors
- File scanning
- Better international phone validation
- Local named-entity recognition
- Browser extension support
- Prompt interception before submission
- Configurable severity policies
