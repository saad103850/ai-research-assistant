# AI Research Assistant using Agentic AI

An AI-powered research assistant built with Python, Wikipedia API, and Gradio. This project automates basic research workflows by creating a research plan, collecting information, analyzing retrieved content, and generating a structured research report with source links.

## Features

- Research topic input
- Automated research task planning
- Wikipedia-based information retrieval
- Research information collection
- Duplicate research result removal
- Structured research analysis
- Automatic Markdown report generation
- Source URLs included in reports
- Interactive Gradio web interface
- Downloadable research reports

## Technologies Used

- Python
- Google Colab
- Wikipedia API
- Gradio
- PyTorch
- Hugging Face Transformers
- SentencePiece
- Accelerate

## How It Works

1. User enters a research topic.
2. Research Planner creates multiple research tasks.
3. Wikipedia Research Tool searches for relevant information.
4. Research Analyzer cleans and organizes collected information.
5. Report Generator creates a structured Markdown report.
6. Gradio provides an interactive interface for users.

## Project Architecture

```text
User Research Topic
        |
        v
Research Planning Agent
        |
        v
Wikipedia Research Tool
        |
        v
Information Collection
        |
        v
Research Analysis Agent
        |
        v
Report Generation Agent
        |
        v
Final Research Report
        |
        v
Gradio Interface
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/ai-research-assistant.git
```

Navigate to the project folder:

```bash
cd ai-research-assistant
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run the Project

This project was developed in Google Colab.

1. Open `AI_Research_Assistant.ipynb` in Google Colab.
2. Install the required dependencies.
3. Run the notebook cells in order.
4. Enter a research topic.
5. Generate your research report using the Gradio interface.

## Example Research Topics

- Artificial Intelligence in Healthcare
- Machine Learning in Education
- Renewable Energy
- Cybersecurity
- Robotics
- Generative AI

## Output

The assistant generates a Markdown research report containing:

- Research topic
- Overview
- Research findings
- Source links
- Research limitations

## Project Structure

```text
ai-research-assistant/
│
├── AI_Research_Assistant.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Current Limitations

- Research information is retrieved from Wikipedia.
- Research planning currently uses rule-based logic.
- The report generator organizes retrieved summaries rather than performing advanced LLM-based synthesis.
- Search relevance and factual accuracy should be verified.
- The Gradio public share link is temporary.

## Future Improvements

- Integrate an LLM-based research planner.
- Add Google Search or other research sources.
- Implement semantic search and vector databases.
- Add source verification and relevance filtering.
- Add multi-agent collaboration.
- Implement advanced report generation.
- Deploy the application to a cloud platform.

## Learning Outcomes

This project demonstrates practical concepts related to:

- Agentic AI
- AI tool usage
- Research automation
- Information retrieval
- Python functions and modular design
- Report generation
- Gradio application development

## Disclaimer

This is an educational research assistant prototype. Generated research should be verified using reliable academic and primary sources before professional or academic use.

