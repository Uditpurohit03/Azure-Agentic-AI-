# Azure OpenAI Setup Guide

This guide will walk you through setting up Azure OpenAI for the Multi-Agent Interview System.

## Prerequisites

- Azure subscription (free trial available at https://azure.microsoft.com/free/)
- Access to Azure OpenAI Service (may require application approval)

## Step 1: Create Azure OpenAI Resource

### Via Azure Portal:

1. **Sign in to Azure Portal**
   - Go to https://portal.azure.com
   - Sign in with your Microsoft account

2. **Create a new resource**
   - Click "Create a resource" in the top-left
   - Search for "Azure OpenAI"
   - Click "Create"

3. **Configure the resource**
   - **Subscription**: Select your subscription
   - **Resource group**: Create new or select existing
   - **Region**: Choose a region (e.g., East US, West Europe)
   - **Name**: Give it a unique name (e.g., `my-interview-ai`)
   - **Pricing tier**: Select Standard S0
   - Click "Next" through the remaining tabs
   - Click "Create"

4. **Wait for deployment**
   - This typically takes 2-3 minutes
   - Click "Go to resource" when complete

## Step 2: Deploy a Model

1. **Navigate to Azure OpenAI Studio**
   - In your Azure OpenAI resource, click "Go to Azure OpenAI Studio"
   - Or directly visit: https://oai.azure.com/

2. **Create a model deployment**
   - Click "Deployments" in the left sidebar
   - Click "+ Create new deployment"
   - **Model**: Select "gpt-4" (recommended) or "gpt-4-turbo"
   - **Deployment name**: Enter a name (e.g., `gpt-4-deployment`)
     - ⚠️ Remember this name - you'll need it for .env configuration
   - **Model version**: Use the latest available
   - Click "Create"

3. **Note your deployment details**
   - Keep the deployment name handy
   - You'll use this as `AZURE_OPENAI_DEPLOYMENT_NAME` in your .env file

## Step 3: Get Your API Credentials

### Get Endpoint URL:

1. In Azure Portal, go to your Azure OpenAI resource
2. In the left sidebar, click "Keys and Endpoint"
3. Copy the **Endpoint** URL
   - Format: `https://your-resource-name.openai.azure.com/`
   - This is your `AZURE_OPENAI_ENDPOINT`

### Get API Key:

1. On the same "Keys and Endpoint" page
2. Copy **KEY 1** or **KEY 2** (either works)
   - This is your `AZURE_OPENAI_API_KEY`
   - ⚠️ Keep this secret! Never commit to GitHub

## Step 4: Configure Your .env File

Create a `.env` file in your project root:

```bash
# Copy the example file
cp .env.example .env
```

Edit `.env` with your credentials:

```env
AZURE_OPENAI_ENDPOINT=https://your-resource-name.openai.azure.com/
AZURE_OPENAI_API_KEY=your-actual-api-key-here
AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4-deployment
AZURE_OPENAI_API_VERSION=2024-02-15-preview
```

**Example:**
```env
AZURE_OPENAI_ENDPOINT=https://my-interview-ai.openai.azure.com/
AZURE_OPENAI_API_KEY=1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p
AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4-deployment
AZURE_OPENAI_API_VERSION=2024-02-15-preview
```

## Step 5: Verify Your Setup

Run the test script:

```python
from dotenv import load_dotenv
import os
from langchain_openai import AzureChatOpenAI

# Load environment variables
load_dotenv()

# Create client
llm = AzureChatOpenAI(
    azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT"),
    api_key=os.getenv("AZURE_OPENAI_API_KEY"),
    azure_deployment=os.getenv("AZURE_OPENAI_DEPLOYMENT_NAME"),
    api_version=os.getenv("AZURE_OPENAI_API_VERSION")
)

# Test the connection
try:
    response = llm.invoke("Hello, how are you?")
    print("✓ Connection successful!")
    print(f"Response: {response.content}")
except Exception as e:
    print(f"⚠️ Error: {e}")
```

If you see "✓ Connection successful!" - you're ready to go!

## Optional: Azure Blob Storage Setup

If you want to persist interview data to cloud storage:

### Create Storage Account:

1. In Azure Portal, create a new "Storage account" resource
2. Configure:
   - **Name**: Unique name (e.g., `interviewstorage123`)
   - **Region**: Same as your OpenAI resource
   - **Performance**: Standard
   - **Redundancy**: LRS (locally-redundant storage)
3. Create the resource

### Create Containers:

1. In your storage account, go to "Containers"
2. Create two containers:
   - `job-descriptions`
   - `interview-transcripts`
3. Set access level to "Private"

### Get Connection String:

1. In your storage account, go to "Access keys"
2. Copy "Connection string" from key1 or key2
3. Add to your `.env`:

```env
AZURE_STORAGE_CONNECTION_STRING=DefaultEndpointsProtocol=https;AccountName=...
```

## Troubleshooting

### "Access Denied" Error

- **Cause**: Azure OpenAI access not granted
- **Solution**: Apply for access at https://aka.ms/oai/access
- Processing takes 1-2 business days

### "Model Not Found" Error

- **Cause**: Deployment name mismatch
- **Solution**: Verify deployment name in Azure OpenAI Studio matches .env file

### "Invalid API Key" Error

- **Cause**: Incorrect or expired API key
- **Solution**: 
  - Copy the key again from Azure Portal
  - Ensure no extra spaces in .env file
  - Try regenerating the key in Azure Portal

### "Quota Exceeded" Error

- **Cause**: API rate limit reached
- **Solution**: 
  - Check your quota in Azure Portal under "Quotas"
  - Request quota increase if needed
  - Implement rate limiting in code

### "Region Not Available" Error

- **Cause**: GPT-4 not available in selected region
- **Solution**: 
  - Check model availability: https://learn.microsoft.com/azure/ai-services/openai/concepts/models
  - Try different region (East US, West Europe usually have availability)

## Cost Optimization

### Estimate Costs:

- GPT-4: ~$0.03 per 1K prompt tokens, ~$0.06 per 1K completion tokens
- Average interview session: ~10K-20K tokens
- Estimated cost per interview: $0.50 - $1.50

### Tips to Reduce Costs:

1. **Use GPT-3.5-Turbo for development**
   ```env
   AZURE_OPENAI_DEPLOYMENT_NAME=gpt-35-turbo
   ```

2. **Set token limits**
   ```python
   llm = AzureChatOpenAI(
       max_tokens=1000,  # Limit response length
       ...
   )
   ```

3. **Cache results during testing**
   - Save session data and reuse for development
   - Don't re-run evaluations on same data

4. **Monitor usage**
   - Check "Cost Management" in Azure Portal
   - Set up budget alerts

## Security Best Practices

1. **Never commit .env files**
   - Add `.env` to `.gitignore`
   - Use `.env.example` as template

2. **Rotate API keys regularly**
   - Regenerate keys every 90 days
   - Use Azure Key Vault for production

3. **Use managed identities in production**
   - Avoid storing keys in code
   - Use Azure AD authentication when possible

4. **Implement rate limiting**
   - Prevent abuse and unexpected costs
   - Use Azure API Management for production

## Next Steps

Once setup is complete:

1. ✅ Test the connection with the verification script
2. ✅ Run the Jupyter notebook: `multi_agent_interview_system.ipynb`
3. ✅ Try the example interview workflow
4. ✅ Customize for your specific use case

## Additional Resources

- **Azure OpenAI Documentation**: https://learn.microsoft.com/azure/ai-services/openai/
- **LangChain Documentation**: https://python.langchain.com/docs/
- **Azure OpenAI Pricing**: https://azure.microsoft.com/pricing/details/cognitive-services/openai-service/
- **Model Availability**: https://learn.microsoft.com/azure/ai-services/openai/concepts/models

## Support

If you encounter issues:

1. Check the troubleshooting section above
2. Review Azure OpenAI documentation
3. Open an issue on GitHub
4. Contact Azure support for platform-specific issues

---

**Ready to start?** Return to the main [README.md](README.md) for usage instructions!
