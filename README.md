### Running backend server

```
cd backend
uv init --bare
uv python pin 3.12
uv add -r requirements.txt
uv run uvicorn server:app --reload
```

### Running frontend

```
yarn install
yarn dev
```

### Set Up AWS Environment (in a .env file inside backend)

```
# AWS Configuration
AWS_ACCOUNT_ID=your_aws_account_id
DEFAULT_AWS_REGION=us-east-1

# OpenAI Configuration  
OPENAI_API_KEY=your_openai_api_key

# Project Configuration
PROJECT_NAME=twin

#Bedrock
BEDROCK_MODEL_ID
```