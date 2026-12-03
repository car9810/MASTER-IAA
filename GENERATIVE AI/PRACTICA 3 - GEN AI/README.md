
# GenAI Marketing Studio

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Amazon Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-232F3E?logo=amazonwebservices&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Status](https://img.shields.io/badge/Status-Prototype-blue)

## Overview

GenAI Marketing Studio is a generative AI web application designed to support content creation and collaborative workflows in marketing and advertising agencies.

The application integrates large language models and image generation models through Amazon Bedrock, providing a unified interface for visual content generation, text editing, version tracking and human review.

Developed as part of the Master's Degree in Applied Artificial Intelligence at Instituto Europeo de Posgrado (IEP).

## Objectives

- Integrate generative AI models into a practical business application.
- Support marketing content creation and editing.
- Implement collaborative workflows with different user roles.
- Provide content traceability through version history.
- Explore responsible AI practices and basic security mechanisms.

## Key Features

### AI Image Generation

- Text-to-image generation using Stable Diffusion 3.5 Large.
- Customizable visual styles: realism, anime, oil painting and minimalism.
- Multiple aspect ratios.
- Automatic prompt enhancement and negative prompts.
- Image gallery and PNG downloads.

### AI Content Editing

Integration with Anthropic Claude for:

- Text summarization.
- Content expansion.
- Grammar and style correction.
- Generation of alternative marketing copy.
- Task-specific inference parameters.

### Version Management

- Persistent content history.
- Side-by-side version comparison.
- Restoration of previous versions.
- Tracking of users, actions and timestamps.

### Collaborative Workflows

| Role | Main capabilities |
|---|---|
| Designer | Image generation and visual content creation |
| Copywriter | Text editing and version restoration |
| Approver | Image generation, content editing and human review |

Users can also publish comments and notes associated with each project.

## Technologies

| Technology | Purpose |
|---|---|
| Python | Application logic and backend development |
| Streamlit | Interactive web interface |
| Amazon Bedrock | Generative AI model integration |
| Anthropic Claude | Natural language generation and editing |
| Stable Diffusion 3.5 Large | AI image generation |
| Boto3 | AWS SDK and API integration |
| SQLite | Local data persistence |

## Application Architecture

```mermaid
flowchart TD
    A[User] --> B[Streamlit Interface]
    B --> C[Input Validation and Moderation]
    C --> D[Application Logic]
    D --> E[Amazon Bedrock]
    E --> F[Anthropic Claude]
    E --> G[Stable Diffusion 3.5 Large]
    F --> H[Generated Text]
    G --> I[Generated Images]
    H --> J[SQLite Database]
    I --> J
    D --> J
    J --> B
```

The application uses Amazon Bedrock Runtime through Boto3 to invoke generative AI models. Text versions, generated images and comments are stored locally in SQLite.

## Responsible AI and Security

The prototype incorporates several basic security and responsible AI mechanisms:

- Input validation and keyword-based content moderation.
- Pattern-based prompt injection detection.
- System prompts with explicit behavioral constraints.
- Text output moderation.
- Interface-level role restrictions.
- Human review through the Approver role.
- Content traceability through version history.

These mechanisms demonstrate responsible AI concepts but do not constitute production-grade security.

## Project Structure

```text
.
├── app.py
├── requirements.txt
├── .env.example
├── genai_marketing.db
└── README.md
```

## Installation and Setup

### 1. Prerequisites

- Python 3.10 or higher recommended.
- AWS account with Amazon Bedrock access.
- Permissions to invoke the configured AI models.

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Windows (Git Bash):

```bash
source .venv/Scripts/activate
```

Linux / macOS:

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure AWS

Configure AWS credentials using AWS CLI, IAM or another supported authentication mechanism.

The following environment variables can be configured:

- `AWS_REGION`
- `CLAUDE_MODEL_ID`
- `IMAGE_MODEL_ID`

See `.env.example` for configuration examples.

The selected models must be available in the configured AWS region.

Note: the application does not automatically load `.env` files. Environment variables must be configured before running the application.

### 5. Run the Application

```bash
streamlit run app.py
```

Open the application in your browser:

```text
http://localhost:8501
```

## Example Use Case

A marketing agency preparing a campaign for sustainable footwear can use the application to:

1. Generate promotional product images.
2. Select different visual styles and aspect ratios.
3. Create and refine advertising copy.
4. Generate alternative content versions.
5. Compare and restore previous versions.
6. Collect feedback from team members.
7. Review the final content before publication.

## Project Outcome

The project implements a functional prototype that combines generative AI services, an interactive web interface, local data persistence and collaborative content management within a single application.

It demonstrates practical skills in Python development, cloud API integration, prompt engineering, generative AI and responsible AI.

## Limitations and Future Improvements

- Implement secure authentication and authorization.
- Integrate Amazon Bedrock Guardrails.
- Improve prompt injection detection and content moderation.
- Migrate local storage to managed cloud services.
- Implement automated testing and monitoring.
- Add advanced auditing and usage tracking.
- Introduce encryption and secure data management.
- Evaluate generated content quality and model performance.

## Project Status

Academic prototype developed for educational and portfolio purposes. Not intended for production deployment without additional security, testing and infrastructure improvements.

