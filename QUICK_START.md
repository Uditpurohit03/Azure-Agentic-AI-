# Quick Start Guide - Multi-Agent Interview System

## 🚀 Get Started in 5 Minutes

### 1. Prerequisites Check ✅

- [ ] Python 3.8 or higher installed
- [ ] Azure subscription (free trial works!)
- [ ] Azure OpenAI access (apply at https://aka.ms/oai/access)

### 2. Installation Steps

```bash
# Clone or download the repository
git clone <your-repo-url>
cd multi-agent-interview-system

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your Azure credentials (see SETUP_GUIDE.md)
```

### 3. Quick Test

```python
# test_connection.py
from dotenv import load_dotenv
import os
from langchain_openai import AzureChatOpenAI

load_dotenv()

llm = AzureChatOpenAI(
    azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT"),
    api_key=os.getenv("AZURE_OPENAI_API_KEY"),
    azure_deployment=os.getenv("AZURE_OPENAI_DEPLOYMENT_NAME"),
    api_version=os.getenv("AZURE_OPENAI_API_VERSION")
)

response = llm.invoke("Hello!")
print(f"✓ Success: {response.content}")
```

### 4. Run Your First Interview

**Option A: Jupyter Notebook (Recommended)**

```bash
jupyter notebook multi_agent_interview_system.ipynb
```

Then run all cells in order!

**Option B: Python Script**

```python
from orchestrator import InterviewOrchestrator

orchestrator = InterviewOrchestrator()

job_desc = """
Senior Software Engineer
Required: 5+ years Python, cloud experience, team leadership
"""

answers = [
    "I have 7 years of Python development...",
    "I led a team of 5 engineers on a microservices project...",
    # ... more answers
]

results = orchestrator.run_complete_workflow(
    job_description=job_desc,
    candidate_answers=answers
)

orchestrator.display_results()
```

## 📁 File Structure

```
multi-agent-interview-system/
├── 📓 multi_agent_interview_system.ipynb  ← START HERE
├── 📄 README.md                           ← Full documentation
├── 🛠️  SETUP_GUIDE.md                      ← Azure setup instructions
├── 📋 requirements.txt                    ← Dependencies
├── 🔧 .env.example                        ← Config template
├── 📊 Multi_Agent_Interview_System_Presentation.pptx
└── 📝 DEMO_OUTPUT.txt                     ← Sample results
```

## 🎯 What Each Agent Does

1. **Job Analyzer** → Reads job description → Extracts requirements
2. **Question Generator** → Creates 6-10 interview questions → Tailored to role
3. **Answer Evaluator** → Scores responses → Provides feedback
4. **Recommender** → Final decision → Hiring recommendation

## ⚡ Common Issues & Fixes

### "Module not found" error
```bash
pip install -r requirements.txt --upgrade
```

### "Authentication failed" error
- Check your .env file has correct Azure credentials
- Verify API key has no extra spaces
- See SETUP_GUIDE.md for detailed setup

### "Model not found" error
- Ensure deployment name in .env matches Azure OpenAI Studio
- Check model is actually deployed in Azure Portal

## 💡 Tips for Best Results

### For Question Generation:
- Provide detailed job descriptions
- Include specific technical requirements
- Mention experience level needed

### For Answer Evaluation:
- Have candidates provide specific examples
- Encourage quantifiable results (metrics, percentages)
- Look for STAR format (Situation, Task, Action, Result)

### For Cost Optimization:
- Use GPT-3.5-Turbo for testing: `AZURE_OPENAI_DEPLOYMENT_NAME=gpt-35-turbo`
- Cache results during development
- Set reasonable token limits

## 📊 Expected Output

After running a complete workflow, you'll get:

1. **Job Analysis**
   - Role title and summary
   - 6-12 extracted requirements
   - Skills categorized by importance

2. **Interview Questions**
   - 6-10 role-specific questions
   - Mix of technical, behavioral, situational
   - Expected answer points for each

3. **Answer Evaluation**
   - Individual scores (0-10) for each answer
   - Strengths and weaknesses identified
   - Constructive feedback
   - Overall interview score

4. **Final Recommendation**
   - Clear hiring decision (Strongly Recommend / Recommend / Consider / Reject)
   - Key candidate strengths
   - Areas of concern
   - Recommended next steps
   - Session data saved as JSON

## 🔗 Next Steps

1. ✅ Run the demo with sample data
2. ✅ Customize with your job descriptions
3. ✅ Integrate with your hiring workflow
4. ✅ Review the presentation slides
5. ✅ Check out DEMO_OUTPUT.txt for example results

## 📚 Learn More

- **Full Setup**: See SETUP_GUIDE.md
- **Complete Docs**: See README.md
- **Sample Output**: See DEMO_OUTPUT.txt
- **Presentation**: Open the .pptx file

## 🆘 Need Help?

1. Check SETUP_GUIDE.md troubleshooting section
2. Review Azure OpenAI documentation
3. Open an issue on GitHub
4. Verify all prerequisites are met

## 🎉 You're Ready!

Open `multi_agent_interview_system.ipynb` and start building!

---

**Estimated Time to First Interview**: 10-15 minutes (including setup)
