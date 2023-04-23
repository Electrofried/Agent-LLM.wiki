### Configuration

Agent-LLM utilizes a `.env` configuration file to store AI language model settings, API keys, and other options. Use the supplied `.env.example` as a template to create your personalized `.env` file. Configuration settings include:

## .Env settings:  
   coming soon

## Docker Setup (Recommended)

To launch the project using Docker:

1. Install Docker on your system.
2. Access the project's root folder.
3. Execute the following command to build and activate the containers for both the Flask backend server and the frontend React application:
```
docker run -it --pull always -p 80:5000 --env-file=.env ghcr.io/josh-xt/agent-llm:main
```

Access the web interface at http://localhost

### Local Setup (Alternative)

To run Agent-LLM without Docker:


1. Set up and run the frontend:
   1. Head to the `frontend` folder.
   2. Execute the following command to install the necessary dependencies:
   ```
   npm install
   npm run build
   ```
   3. In a separate terminal, navigate to the project's root folder and run the following command to activate the Flask backend server:
   ```
   python app.py
   ```
   4. Return to the `frontend` folder and run the following command to initiate the frontend React application:
   ```
   npm start
   ```