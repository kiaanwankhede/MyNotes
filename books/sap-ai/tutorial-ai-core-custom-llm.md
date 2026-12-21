# Tutorial: Using Custom models on SAP AI Core VIA ollama

*In this tutorial we are going to learn on how to deploy a custom LLM on AI core using ollama for the example we would be taking Gemma as a model from hugging face and deploy it on SAP AI core.*

> [!TIP]
> **🧪 Do it hands-on in MyBTP**
> - [Using Custom models on SAP AI Core VIA ollama](https://kiaanwankhede.github.io/MyBTP/#/practice/item/ai-core-custom-llm): this SAP tutorial as a guided practice, with a check at each step
> - MyBTP is a clickable imitation of the SAP screens: the data, models and SDKs are stand-ins, so results differ from a real SAP AI Core.

## You will learn
- How to Deploy ollama on AI core
- Add models to ollama and inference models

## Prerequisites
Ai core setup and basic knowledge: [Link to documentation](https://developers.sap.com/tutorials/ai-core-setup.html)
Ai core Instance with Standard Plan or Extended Plan
Docker Desktop Setup [Download and Install](https://www.docker.com/products/docker-desktop)
GitHub Account

## 17.1 Architecture Overview
In this tutorial we are deploying ollama an open-source project that serves as a powerful and user-friendly platform for running LLMs on on SAP AI core. which acts as a bridge between the complexities of LLM technology and the desire for an accessible and customizable AI experience.

![image](images/ai-core-custom-llm/img/solution-architecture.png)

We can pick any model from the above model hubs and connect it to AI core for the example we are going to deploy ollama on AI core and enable Gemma and inference the same.

## 17.2 Adding workflow file to github
Workflows for SAP AI Core are created using YAML or JSON files that are compatible with the SAP AI Core schema. Let’s start with adding a Argo Workflow file to manage: `ollama`.

In your GitHub Create a new repository, click **Add file** > **Create new file**.

![image](images/ai-core-custom-llm/img/Picture1.png)

Type `LearningScenarios/ollama.yaml` into the Name your file field. This will automatically create the folder `workflows` and a workflow named `ollama.yaml` inside it.

![image](images/ai-core-custom-llm/img/Picture2.png)

> CAUTION Do not use the name of your workflow file (`ollama.yaml`) as any other identifier within SAP AI Core.

![image](images/ai-core-custom-llm/img/Picture3.png)

Now copy and paste the following snippet to the editor. 
```yaml 
apiVersion: ai.sap.com/v1alpha1
kind: ServingTemplate
metadata:
  name: ollama
  annotations:
    scenarios.ai.sap.com/description: "Run a ollama server on SAP AI Core"
    scenarios.ai.sap.com/name: "ollama"
    executables.ai.sap.com/description: "ollama service"
    executables.ai.sap.com/name: "ollama"
  labels:
    scenarios.ai.sap.com/id: "ollama"
    ai.sap.com/version: "0.0.1"
spec:
  template:
    apiVersion: "serving.kserve.io/v1beta1"
    metadata:
      annotations: |
        autoscaling.knative.dev/metric: concurrency
        autoscaling.knative.dev/target: 1
        autoscaling.knative.dev/targetBurstCapacity: 0
      labels: |
        ai.sap.com/resourcePlan: infer.s
    spec: |
      predictor:
        imagePullSecrets:
        - name: <YOUR_DOCKER_SECRET>
        minReplicas: 1
        maxReplicas: 1
        containers:
        - name: kserve-container
          image: docker.io/<YOUR_DOCKER_USER>/ollama:ai-core
          ports:
            - containerPort: 8080
              protocol: TCP
```
Replace `<YOUR_DOCKER_SECRET>` with Default and replace `<YOUR_DOCKER_USER>` with your docker username. 

**NOTE** - we'll generate the docker image referred here in the following steps.

## 17.3 Create a Docker account and generate a Docker access token and Install Docker
[Sign Up](https://www.docker.com/) for a Docker account.

Click on the profile button (your profile name) and then select **Account Settings**.

![image](images/ai-core-custom-llm/img/Picture4.png)

Select **Security** from the navigation bar and click **New Access Token**.

![image](images/ai-core-custom-llm/img/Picture5.png)

###Creating a Docker Image

Create a directory (folder) named `custom-llm`.
Create a file `Dockerfile`. Paste the following snippet in the file.

```dockerfile
# Specify the base layers (default dependencies) to use
ARG BASE_IMAGE=ubuntu:22.04
FROM ${BASE_IMAGE}

# Update and install dependencies
RUN apt-get update && \
    apt-get install -y \
    ca-certificates \
    nginx \
    curl && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Install ollama
RUN curl -fsSL https://ollama.com/install.sh | sh

# Expose port and set environment variables for ollama
ENV ollama_HOST=0.0.0.0
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
ENV LD_LIBRARY_PATH=/usr/local/nvidia/lib:/usr/local/nvidia/lib64
ENV NVIDIA_DRIVER_CAPABILITIES=compute,utility

# Configure nginx for reverse proxy
RUN echo "events { use epoll; worker_connections 128; } \
    http { \
        server { \
                    listen 8080; \
                        location ^~ /v1/api/ { \
                            proxy_pass http://localhost:11434/api/; \
                            proxy_set_header Host \$host; \
                            proxy_set_header X-Real-IP \$remote_addr; \
                            proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for; \
                            proxy_set_header X-Forwarded-Proto \$scheme; \
                        } \
                        location ^~ /v1/chat/ { \
                            proxy_pass http://localhost:11434/v1/chat/; \
                            proxy_set_header Host \$host; \
                            proxy_set_header X-Real-IP \$remote_addr; \
                            proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for; \
                            proxy_set_header X-Forwarded-Proto \$scheme; \
                        } \
                } \
        }" > /etc/nginx/nginx.conf && \
    chmod -R 777 /var/log/nginx /var/lib/nginx /run

EXPOSE 8080

# Create directory for user nobody SAP AI Core run-time
RUN mkdir -p /nonexistent/.ollama && \
    chown -R nobody:nogroup /nonexistent && \
    chmod -R 770 /nonexistent
#   chmod -R 777 /nonexistent/.ollama

# Start nginx and ollama service
CMD service nginx start && /usr/local/bin/ollama serve

```

in the same directory open terminal and run the following commands:

1.Login to docker hub
```powershell
docker login -u <YOUR_DOCKER_USER> -p <YOUR_DOCKER_ACCESS_TOKEN>
```

2.Build the docker image
```powershell
docker build --platform=linux/amd64 -t docker.io/<YOUR_DOCKER_USER>/ollama:ai-core .
```

3.Push the docker image to docker hub to be used by deployment in SAP AI Core
```powershell
docker push docker.io/<YOUR_DOCKER_USER>/ollama:ai-core
```

## 17.4 Storing docker secrets to AI core

This step is required once. Storing Docker credentials enables SAP AI Core to pull (download) your Docker images from a private Docker repository. Use of a private Docker image prevents others from seeing your content.

Select your SAP AI Core connection under the **Workspaces app**.

Click **Docker Registry Secrets** in the **AI Core Administration app**. Click Add.

A Pop up will appear on screen and add the following Json with the details to your Docker credentials.

```json
{
    ".dockerconfigjson": "{\"auths\":{\"YOUR_DOCKER_REGISTRY_URL\":{\"username\":\"YOUR_DOCKER_USERNAME\",\"password\":\"YOUR_DOCKER_ACCESS_TOKEN\"}}}"
}
```

## 17.5 Onboarding GitHub and application on AI core

Select on your SAP AI Core connection under **Workspaces app** in the SAP AI Launchpad.

![image](images/ai-core-custom-llm/img/Picture6.png)

Under the **Git Repositories** section in **AI Core Administration app**, click **Add**.

> WARNING If you don’t see the AI Core Administration app, check that you had selected your SAP AI Core connection from the Workspaces app. If it is still not visible then ask your SAP AI Launchpad administrator to assign roles to you so that you can access the app.

![image](images/ai-core-custom-llm/img/Picture7.png)

Enter your GitHub repository details (created in the previous step) in the dialog box that appears, and click **Add**.

![image](images/ai-core-custom-llm/img/Picture8.png)

Use the following information as reference:

- **URL:** Paste the URL of your GitHub repository and add the suffix /workflows.

- **Username:** Your GitHub username.

- **Password:** Paste your GitHub Personal Access Token, generated in the previous step.

> Note: Password does not gets validated at time of Adding GitHub Repository its just meant to save GitHub credentials to AI core. Passwords gets validated at time of creating Application or when Application refreshes connection to AI core.

You will see your GitHub onboarding completed in a few seconds. As a next steps we will enable an application on AI core.

![image](images/ai-core-custom-llm/img/Picture9.png)

Go to your SAP AI Launchpad.
In the AI Core **Administration app**, click **Applications** > **Create**.

![image](images/ai-core-custom-llm/img/Picture10.png)

Using the reference below as a guide, specify the details of your application. This form will create your application on your SAP AI Launchpad.

![image](images/ai-core-custom-llm/img/Picture11.png)

Use the following information for reference:

- **Application Name:** An identifier of your choice. learning-scenarios-app is used as an example of best practice in this tutorial because it is a descriptive name.

- **Repository URL:** Your GitHub account URL and repository suffix. This helps you select the credentials to access the repository.

- **Path:** The folder in your GitHub where your workflow is located. For this tutorial it is LearningScenarios.

- **Revision:** The is the unique ID of your GitHub commit. Set this to HEAD to have it automatically refer to the latest commit.

**NOTE:**

1. If creation of application fails, check the ollama.yaml file, and ensure that the names in lines #4, #7, #9, and #11 are unique, and haven't been used previously.

2. Generate a fresh classic git token for authentication, with all necessary privileges provided during creation.

3. Ensure that you have put the correct url in `YOUR_DOCKER_REGISTRY_URL` while setting up docket secret.

4. Refresh the launchpad, and create a fresh application.   

## 17.6 Creating configuration

Go to **ML Operations** > **Configurations**. Click on the **Create** button.

![image](images/ai-core-custom-llm/img/Picture12.png)

Enter the model Name and choose the workflow with following parameters

```json
"name": "ollama",
"scenario_id": "ollama",
"executable_id": "ollama",
```

Then click on **next** > **review and create**.

## 17.7 Deploying Ollama to AI core

In the model click on **create deployment**. A screen will appear

Set duration as standard and click on the **Review** button.

![image](images/ai-core-custom-llm/img/Picture13.png)

Once you create the deployment, wait for the current status to be set to RUNNING.

![image](images/ai-core-custom-llm/img/Picture14.png)

Once the deployment is running, you can access the LLM’s using ollama.

## 17.8 Pulling Gemma inside Ollama deployment

Now we need to import Gemma to our ollama pod before we can inference the model so here we would be using SAP AI API to call pull model call in Ollama.

One script does it all, in order: **get the token → pull the model → list the models → run an inference.** It replaces SAP's separate Postman and Jupyter Notebook parts.

> [!NOTE]
> **📍 Where the values come from**
> - **Token:** your SAP AI Core service key (BTP cockpit → Instances and Subscriptions → your SAP AI Core instance → Service Keys). Access Token URL = the key's `url` + `/oauth/token`; Client ID = `clientid`; Client Secret = `clientsecret`; grant type Client Credentials.
> - **Deployment URL:** AI Launchpad → ML Operations → Deployments → your Ollama deployment. Ollama's own API sits under `/v1` of it, as in SAP's calls (`{{deploymentUrl}}/v1/api/tags`).
> - **Resource group:** the one you deployed Ollama in, sent as the `AI-Resource-Group` header.

```python
import json
import requests

# Your values
KEY = json.load(open("key.json"))          # the SAP AI Core service key (BTP cockpit → your AI Core instance → Service Keys)
DEPLOYMENT_URL = "<deployment URL>"        # AI Launchpad → ML Operations → Deployments → your Ollama deployment
RESOURCE_GROUP = "default"                 # the resource group you deployed Ollama in
MODEL = "gemma:2b"

# 1. Get the token (OAuth client credentials, from the service key)
token = requests.post(KEY["url"] + "/oauth/token",
                      data={"grant_type": "client_credentials"},
                      auth=(KEY["clientid"], KEY["clientsecret"]), timeout=30)
token.raise_for_status()
headers = {"Authorization": f"Bearer {token.json()['access_token']}",
           "AI-Resource-Group": RESOURCE_GROUP}
ollama = DEPLOYMENT_URL + "/v1"            # Ollama's API sits under /v1 of the deployment URL

# 2. Pull the model into the Ollama deployment (the download can take minutes)
pull = requests.post(f"{ollama}/api/pull", headers=headers,
                     json={"model": MODEL, "stream": False}, timeout=900)
pull.raise_for_status()
print("Pull:", pull.json()["status"])

# 3. List the models now in the deployment
tags = requests.get(f"{ollama}/api/tags", headers=headers, timeout=30)
tags.raise_for_status()
print("Models:", [m["name"] for m in tags.json()["models"]])

# 4. Inference
answer = requests.post(f"{ollama}/api/generate", headers=headers, json={
    "model": MODEL,
    "prompt": "What color is the sky at different times of the day? Respond in JSON",
    "format": "json",      # JSON mode
    "stream": False,       # one reply, not a stream
}, timeout=300)
answer.raise_for_status()
print("Answer:", answer.json()["response"])
```

- **Pull** downloads the model into the running Ollama pod. SAP's Postman body uses `"name"`, its notebook `"model"`; current Ollama takes `model`.
- **The answer** is in the reply's `response` field. With `"format": "json"` it is a JSON string.
- 🔒 Keep `key.json` out of Git and chats: it holds the client secret for the whole AI Core instance.

## 17.9 Inferencing Gemma

Step 4 of the script in 17.8. To try another model, change `MODEL` (for example `"llava-phi3"`, as in chapter 18) and run the script again: the pull adds it to the same Ollama deployment.

## How this chapter was checked

- **21 Dec 2026, at your request:** SAP's separate Postman and Jupyter Notebook parts in 17.8 and 17.9 were replaced by one Python script (token, pull, list, inference).
- **Run:** Python 3.13 against a local stand-in for the token service, AI Core and Ollama. It checked that the token request uses the service key's client ID and secret with client credentials, that the three Ollama calls go to the deployment URL + `/v1/api/pull`, `/v1/api/tags` and `/v1/api/generate` with the bearer token and the resource-group header, and that the answers are read correctly. No real AI Core or Gemma call was made.

Previous: [Tutorial: Retrieval Augmented Generation using generative-ai-hub-sdk and HANA vector search](tutorial-ai-core-genai-hana-vector.md) · Next: [Tutorial: Using small language models on SAP AI Core](tutorial-ai-core-custom-slm.md)
