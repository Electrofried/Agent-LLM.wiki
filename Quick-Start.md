## Quick Start for OpenAPI

1. Obtain an OpenAI API key from [OpenAI](https://platform.openai.com).
2. Set the `OPENAI_API_KEY` in your `.env` file using the provided [.env.example](https://github.com/Josh-XT/Agent-LLM/blob/main/.env.example) as a template.
3. Run the following Docker command in the folder with your `.env` file:

```
docker compose up -d --build
```

4. Access the web interface at http://localhost

For more detailed setup and configuration instructions, refer to the wiki.

## Development Environment Installation and Setup

1. Clone the repository.
```
git clone https://github.com/Josh-XT/Agent-LLM
```
2. Install the required Python packages:
```
pip install -r requirements.txt
```
3. Configure the necessary environment variables in the `.env` file using `.env.example` as a template.
4. Launch Agent-LLM using Docker (recommended) or by following the steps in the "Local Setup (Alternative)" section to set up the frontend and run the `app.py` script.
