# Multi-Agent AI Interview System

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-Latest-green)](https://github.com/langchain-ai/langchain)
[![Azure](https://img.shields.io/badge/Azure-OpenAI-0078D4)](https://azure.microsoft.com/en-us/products/ai-services/openai-service)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An intelligent multi-agent AI system that automates the interview process using LangChain and Azure OpenAI. The system analyzes job descriptions, generates role-specific interview questions, evaluates candidate answers, and produces structured hiring recommendations through coordinated agent workflows.

## 🎯 Features

- **🤖 Four Specialized AI Agents:**
  - **Job Description Analyzer**: Extracts requirements and categorizes skills
  - **Question Generator**: Creates tailored interview questions
  - **Answer Evaluator**: Provides detailed candidate assessment
  - **Recommendation Generator**: Produces final hiring decisions

- **💾 Session Memory**: Maintains context across the entire interview workflow
- **📊 Structured Outputs**: Uses Pydantic models for consistent, parseable results
- **🔄 Coordinated Workflow**: Orchestrated multi-stage process
- **☁️ Azure Integration**: Optional blob storage for data persistence
- **📈 Comprehensive Analytics**: Detailed evaluations with scoring and feedback

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                  INTERVIEW ORCHESTRATOR                      │
│                  (Workflow Coordinator)                      │
└──────────────┬──────────────────────────────────────────────┘
               │
               ├──► [1] Job Description Analyzer
               │    ├─ Extracts requirements
               │    ├─ Categorizes skills
               │    └─ Determines experience level
               │
               ├──► [2] Question Generator
               │    ├─ Creates role-specific questions
               │    ├─ Balances technical/behavioral
               │    └─ Defines expected answers
               │
               ├──► [3] Answer Evaluator
               │    ├─ Scores each response
               │    ├─ Identifies strengths/weaknesses
               │    └─ Provides detailed feedback
               │
               └──► [4] Recommendation Generator
                    ├─ Analyzes overall performance
                    ├─ Makes hiring decision
                    └─ Suggests next steps

┌─────────────────────────────────────────────────────────────┐
│                   SESSION MEMORY                             │
│  • Job Analysis  • Questions  • Answers  • Evaluations     │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                  AZURE OPENAI (GPT-4)                       │
│              Natural Language Understanding                  │
└─────────────────────────────────────────────────────────────┘
```

## 📋 Prerequisites

- **Azure subscription** with OpenAI service enabled
- **Python 3.8+**
- **Azure OpenAI API access**
- (Optional) **Azure Blob Storage** for data persistence

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/multi-agent-interview-system.git
cd multi-agent-interview-system
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory:

```env
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_API_KEY=your-api-key-here
AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4
AZURE_OPENAI_API_VERSION=2024-02-15-preview

# Optional: For Azure Blob Storage
AZURE_STORAGE_CONNECTION_STRING=your-connection-string-here
```

## 💻 Usage

### Quick Start (Jupyter Notebook)

Open and run `multi_agent_interview_system.ipynb`:

```bash
jupyter notebook multi_agent_interview_system.ipynb
```

### Programmatic Usage

```python
from orchestrator import InterviewOrchestrator

# Initialize the orchestrator
orchestrator = InterviewOrchestrator()

# Define job description
job_description = """
Senior Data Scientist position requiring:
- 5+ years ML experience
- Python, SQL expertise
- Deep learning frameworks (TensorFlow, PyTorch)
- Production ML deployment experience
"""

# Candidate answers (collected during interview)
candidate_answers = [
    "I have 6 years of ML experience, built recommendation systems...",
    "I implemented monitoring using MLflow and custom dashboards...",
    # ... more answers
]

# Run complete workflow
results = orchestrator.run_complete_workflow(
    job_description=job_description,
    candidate_answers=candidate_answers,
    num_questions=6
)

# Display results
orchestrator.display_results()
```

## 📊 Sample Output

### Generated Questions

```
Q1 [Technical - Senior]: Describe a machine learning project where you 
deployed a model to production. What challenges did you face?

Q2 [Behavioral - Mid]: Tell me about a time when your model's performance 
degraded in production. How did you identify and resolve the issue?

Q3 [Situational - Senior]: How would you approach a classification problem 
with severely imbalanced classes and limited labeled data?
```

### Answer Evaluation

```
Score: 8.5/10

✅ Strengths:
  • Provided concrete example with metrics (35% engagement increase)
  • Demonstrated knowledge of deployment tools (Docker, Kubernetes)
  • Showed understanding of production-scale challenges

⚠️ Areas for Improvement:
  • Could have elaborated on monitoring strategies

💬 Feedback: Strong response demonstrating real-world ML deployment 
experience with measurable business impact.
```

### Final Recommendation

```
✓ STRONGLY RECOMMEND
Overall Score: 8.7/10

Key Strengths:
  ✓ Proven ML deployment experience
  ✓ Strong technical fundamentals
  ✓ Excellent communication skills
  ✓ Leadership & mentoring ability

Next Steps:
  1. Schedule technical deep-dive
  2. Arrange team culture fit session
  3. Check references from ML projects
  4. Prepare competitive offer
```

## 🗂️ Project Structure

```
multi-agent-interview-system/
├── README.md
├── requirements.txt
├── .env.example
├── multi_agent_interview_system.ipynb    # Main notebook
├── src/
│   ├── __init__.py
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── job_analyzer.py              # Job description analyzer
│   │   ├── question_generator.py        # Question generation
│   │   ├── answer_evaluator.py          # Answer evaluation
│   │   └── recommendation_generator.py  # Final recommendation
│   ├── orchestrator.py                  # Multi-agent orchestrator
│   ├── memory.py                        # Session memory manager
│   ├── models.py                        # Pydantic data models
│   └── utils.py                         # Utility functions
├── examples/
│   ├── sample_job_descriptions/
│   └── sample_interviews/
├── docs/
│   └── Multi_Agent_Interview_System_Presentation.pptx
└── tests/
    └── test_agents.py
```

## 🛠️ Technology Stack

| Component | Technology |
|-----------|-----------|
| **LLM Platform** | Azure OpenAI Service (GPT-4) |
| **Framework** | LangChain, LangChain-OpenAI |
| **Data Validation** | Pydantic |
| **Storage** | Azure Blob Storage (optional) |
| **Language** | Python 3.8+ |

## 🔧 Configuration

### Agent Temperature Settings

Each agent uses optimized temperature settings:

- **Job Analyzer**: 0.3 (precise extraction)
- **Question Generator**: 0.7 (creative questions)
- **Answer Evaluator**: 0.3 (consistent scoring)
- **Recommendation Generator**: 0.4 (balanced decision-making)

### Customization Options

```python
# Adjust number of questions
results = orchestrator.run_complete_workflow(
    job_description=job_desc,
    candidate_answers=answers,
    num_questions=10  # Default: 6
)

# Use different Azure OpenAI deployment
from agents import create_azure_llm

custom_llm = create_azure_llm(
    deployment_name="gpt-4-turbo",
    temperature=0.5
)
```

## 📸 Screenshots

See the `/docs` folder for presentation slides with visual examples.

## 🚧 Future Enhancements

- [ ] **Video Analysis**: Analyze candidate body language and communication
- [ ] **Web Interface**: User-friendly portal for HR teams
- [ ] **Candidate Comparison**: Side-by-side evaluation of multiple candidates
- [ ] **Multi-language Support**: Conduct interviews in various languages
- [ ] **Advanced Analytics**: Historical trends and insights dashboard
- [ ] **ATS Integration**: Connect with applicant tracking systems
- [ ] **Real-time Interview**: Live interview question adaptation
- [ ] **Bias Detection**: Identify and mitigate evaluation biases

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **LangChain** for the powerful agent framework
- **Azure OpenAI** for state-of-the-art language models
- **Anthropic** for inspiration on multi-agent systems

## 📞 Contact

For questions or feedback, please open an issue or contact:
- Email: your.email@example.com
- LinkedIn: [Your Profile](https://linkedin.com/in/yourprofile)

## 📚 Documentation

For detailed documentation, see:
- [API Reference](docs/API.md)
- [Agent Design](docs/AGENTS.md)
- [Deployment Guide](docs/DEPLOYMENT.md)

---

**Made with ❤️ using LangChain and Azure OpenAI**
