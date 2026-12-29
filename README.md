# wayfair-ai-automation-2027

AI agents for Wayfair's Rugs team

## Getting started
 
### 1. Set up n8n
 
Choose one option.
 
**Option A: n8n Cloud**
 
Create an account at [n8n.io](https://n8n.io) and start the free trial.
 
**Option B: Docker**
 
1. Install [Docker Desktop](https://docs.docker.com/get-docker/) and make sure it is running.
2. Download the n8n image:
 
   ```bash
   docker pull docker.n8n.io/n8nio/n8n
   ```
 
3. Start n8n:
 
   ```bash
   docker volume create n8n_data
   docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```
 
4. Open <http://localhost:5678> in your browser and create the owner account when prompted.
 
Your workflows are saved in the `n8n_data` volume, so they are still there after a restart.
 
### 2. Import the agents
 
1. Download the JSON files from this repository.
2. In n8n, create a new workflow.
3. Open the workflow's menu (**...**) and choose **Import JSON**.
4. Select a JSON file, then save the workflow.
5. Repeat for each JSON file.

### 3. Run the agents

1. Open an imported workflow.
2. If any nodes ask for credentials (e.g., API keys), add your own.
3. Execute the workflow.
