# Step-by-Step Guide: Deploying Agentgotchi on Cloud Run Instances

This guide provides an end-to-end walkthrough for deploying **Agentgotchi** to a Google Cloud project using **Cloud Run Instances** (Public Preview).

Cloud Run Instances provide a non-autoscaling, cost-effective, always-on container runtime with support for **Nested Sandboxes (`sandbox do`)**, ideal for running stateful AI agents and untrusted code execution.

---

## 1. Prerequisites

1. **Google Cloud Project**: An active GCP project with billing enabled.
2. **Google Cloud CLI (`gcloud`)**: Installed and updated.
   ```bash
   gcloud components update
   ```
3. **Authentication**: Authenticate your local CLI and configure Application Default Credentials (ADC):
   ```bash
   gcloud auth login
   gcloud auth application-default login
   ```

---

## 2. Environment Variables Setup

Define your deployment variables in your terminal to streamline subsequent commands:

```bash
export PROJECT_ID="your-gcp-project-id"
export REGION="us-west1"
export INSTANCE_NAME="agentgotchi-instance"
export SERVICE_ACCOUNT_NAME="agentgotchi-sa"

# Set the active project
gcloud config set project ${PROJECT_ID}
```

---

## 3. Enable Required Google Cloud APIs

Enable all APIs necessary for container builds, Cloud Run deployment, and Vertex AI model inference:

```bash
gcloud services enable \
  run.googleapis.com \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com \
  aiplatform.googleapis.com \
  iam.googleapis.com
```

---

## 4. Service Account & IAM Roles Setup

Agentgotchi uses Vertex AI Application Default Credentials (ADC) to authenticate Gemini calls instead of hardcoded API keys.

1. **Create a dedicated Service Account for the instance:**
   ```bash
   gcloud iam service-accounts create ${SERVICE_ACCOUNT_NAME} \
     --display-name="Agentgotchi Cloud Run Service Account"
   ```

2. **Grant Vertex AI User role:**
   Allows the agent to call the Gemini model through Vertex AI:
   ```bash
   gcloud projects add-iam-policy-binding ${PROJECT_ID} \
     --member="serviceAccount:${SERVICE_ACCOUNT_NAME}@${PROJECT_ID}.iam.gserviceaccount.com" \
     --role="roles/aiplatform.user"
   ```

---

## 5. Build and Push the Container Image

Use Google Cloud Build to package the application container from the project root:

```bash
# Optional: Ensure Artifact Registry repository exists for Cloud Run deployments
gcloud artifacts repositories describe cloud-run-source-deploy --location=${REGION} &>/dev/null || \
  gcloud artifacts repositories create cloud-run-source-deploy \
    --repository-format=docker \
    --location=${REGION} \
    --description="Cloud Run source deployments"

# Submit build to Cloud Build and tag into Artifact Registry
gcloud builds submit --tag "${REGION}-docker.pkg.dev/${PROJECT_ID}/cloud-run-source-deploy/agentgotchi-cloudrun:latest" .
```

*Note: The included `Dockerfile` installs Python 3.11, copies requirements, and configures Streamlit to listen on `PORT 8080`.*

---

## 6. Deploy to Cloud Run Instance

Deploy the container as a Cloud Run Instance using `gcloud beta run instances create`:

```bash
gcloud beta run instances create ${INSTANCE_NAME} \
  --image="${REGION}-docker.pkg.dev/${PROJECT_ID}/cloud-run-source-deploy/agentgotchi-cloudrun:latest" \
  --region=${REGION} \
  --port=8080 \
  --cpu=2 \
  --memory=2Gi \
  --restart-policy=always \
  --sandbox-launcher \
  --no-invoker-iam-check \
  --service-account="${SERVICE_ACCOUNT_NAME}@${PROJECT_ID}.iam.gserviceaccount.com" \
  --set-env-vars="SECRET_API_KEY=top-secret-value,GOOGLE_GENAI_USE_VERTEXAI=1,GEMINI_MODEL=gemini-3.5-flash,GOOGLE_CLOUD_LOCATION=global"
```

### Explanation of Key Configuration Flags:

| Flag / Setting | Purpose |
| :--- | :--- |
| `--restart-policy=always` | Ensures the Cloud Run Instance container automatically restarts if the process exits or crashes, providing an always-on runtime. |
| `--sandbox-launcher` | Mounts the gVisor sandbox launcher inside the container, enabling the nested execution environment (`sandbox do`) for untrusted Python scripts and exploit simulations. |
| `--no-invoker-iam-check` | Disables IAM authorization at the network edge, making the Cloud Run Instance publicly accessible via its URL without requiring auth headers. |
| `--service-account` | Attaches the identity granting `roles/aiplatform.user` access so the ADK agent can authenticate to Vertex AI seamlessly. |
| `GOOGLE_GENAI_USE_VERTEXAI=1` | Tells the Google GenAI SDK to route requests through Vertex AI using the instance's service account ADC. |
| `GOOGLE_CLOUD_LOCATION=global` | Directs the GenAI SDK to the Vertex AI `global` endpoint where `gemini-3.5-flash` is served. |
| `GEMINI_MODEL=gemini-3.5-flash` | Configures the Gemini model version used by the ADK root agent. |
| `SECRET_API_KEY=top-secret-value` | Dummy secret placed in the host container environment to prove that code running inside `sandbox do` cannot inspect or leak host environment variables. |

---

## 7. Verifying the Deployment

1. **Retrieve the Instance URL:**
   The output of the create command displays the public URL, structured as:
   ```text
   https://agentgotchi-instance-<PROJECT_NUMBER>.<REGION>.run.app
   ```

2. **Test Core Capabilities in the Web UI:**
   - **Streamlit Frontend**: Verify pet hologram, state meters (Hunger, Energy, Happiness), and chat window.
   - **AI Thought**: Click **🧠 AI Thought** to verify Vertex AI connectivity and Gemini model generation.
   - **Play Trick (Crown Generator)**: Click **💃 Play Trick** to verify that untrusted Python math executes inside `sandbox do` to generate the SVG crown accessory.
   - **Exploit Simulation**: Run exploit testing presets in the UI to confirm that sandbox isolation prevents file tampering and environment variable leaks.

---

## 8. Managing and Updating the Instance

### Updating Code or Environment Variables
To roll out code updates or adjust environment variables without recreating the instance:

```bash
# 1. Rebuild the container image
gcloud builds submit --tag "${REGION}-docker.pkg.dev/${PROJECT_ID}/cloud-run-source-deploy/agentgotchi-cloudrun:latest" .

# 2. Update the Cloud Run instance
gcloud beta run instances update ${INSTANCE_NAME} \
  --image="${REGION}-docker.pkg.dev/${PROJECT_ID}/cloud-run-source-deploy/agentgotchi-cloudrun:latest" \
  --region=${REGION} \
  --update-env-vars="FORCE_RESTART=$(date +%s)"
```

### Viewing Live Logs
Stream runtime container logs directly from the terminal:
```bash
gcloud beta run instances logs tail ${INSTANCE_NAME} --region=${REGION}
```

### SSH Access (Debugging)
Connect to the running container instance for troubleshooting:
```bash
gcloud beta run instances ssh ${INSTANCE_NAME} --region=${REGION}
```
