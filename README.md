# AI-Powered Competitor News Monitor & Weekly Digest

This project is an automated n8n workflow that collects recent AI and automation news, filters and cleans the articles, uses an OpenAI model to generate a concise weekly digest, and sends the result through Gmail.

## Workflow Overview

The workflow runs every Monday at 9:00 AM Eastern Time and follows this pipeline:

1. Schedule Trigger starts the workflow.
2. Two HTTP Request nodes retrieve RSS feeds from:
   - TechCrunch AI
   - VentureBeat AI
3. XML nodes convert the RSS responses into structured JSON.
4. A Merge node combines both feeds.
5. A JavaScript Code node:
   - Extracts article data
   - Removes duplicates
   - Keeps articles from the previous seven days
   - Filters for AI and automation relevance
   - Cleans HTML from descriptions
   - Balances both news sources
   - Limits the input to 15 articles
6. GPT-4.1 mini creates a weekly summary and exactly five key takeaways.
7. A formatting Code node converts the response into a styled HTML email.
8. Gmail sends the completed digest.

## Architecture

![Complete n8n workflow](workflow-screenshot.png)

## Design Choices

I selected TechCrunch AI and VentureBeat AI because they provide complementary coverage. TechCrunch focuses strongly on AI products, startups, funding, and consumer technology, while VentureBeat provides deeper enterprise AI, infrastructure, security, and automation reporting.

The OpenAI prompt instructs the model to use only the supplied article content, avoid unsupported claims, include complete article links, produce exactly five distinct takeaways, and represent both sources when suitable articles are available.

The final digest contains a short weekly overview followed by five linked takeaways in a clean HTML email format.

## Sample Output

A successful generated digest is available here:

[View the sample weekly digest](sample-digest.pdf)

## Workflow File

The credential-free n8n workflow export is available here:

[Download the n8n workflow JSON](focuskpi-n8n-workflow.json)

To use it:

1. Import the JSON file into n8n.
2. Add your own OpenAI API credential.
3. Connect your Gmail account through OAuth.
4. Confirm the workflow timezone is set to `America/New_York`.
5. Publish the workflow.

No API keys, Gmail tokens, passwords, or secret credential values are included in this repository.

## AI Tools Used

- **Claude:** Primary development assistant for workflow planning, n8n configuration, JavaScript logic, prompt refinement, and troubleshooting.
- **ChatGPT:** Used for second-pass architecture review and troubleshooting.
- **OpenAI GPT-4.1 mini:** Runtime model used inside n8n to generate the weekly digest.

Claude development chat:

[View the shared Claude conversation](https://claude.ai/share/f54ced4b-deb7-44bb-8924-6cd0c87783d2)

## Technology Stack

- n8n
- JavaScript
- OpenAI API
- GPT-4.1 mini
- RSS/XML
- Gmail OAuth
- HTML email formatting

