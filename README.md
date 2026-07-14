# Ollama Granite Serve

A Dockerized setup to serve the `granite3.3:2b` model via Ollama, protected by an OpenResty reverse proxy with API Key authentication.

## Features

- **Ollama**: Serves the `granite3.3:2b` model.
- **OpenResty (Nginx + Lua)**: Acts as a reverse proxy and handles Bearer Token authentication.
- **Automatic Model Pulling**: A helper container automatically pulls the specified model on startup.
- **Cloudflare Quick Tunnel**: Provides a public URL to access your protected API from anywhere without port forwarding.
- **Security**: Underlying Ollama API is not exposed; all requests must go through the proxy with a valid `API_KEY`.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Getting Started

### 1. Configuration

Create a `.env` file from the example:

```bash
cp .env.example .env
```

Open `.env` and set your desired `API_KEY`:

```env
API_KEY=your_secure_random_string_here
```

### 2. Launch

Start the services using Docker Compose:

```bash
docker compose up -d
```

### 3. Verify Model Loading

The `model-puller` service will start downloading the `granite3.3:2b` model. You can monitor the progress:

```bash
docker logs -f model-puller
```

### 4. Get Public URL (Cloudflare Tunnel)

To get your temporary public URL provided by Cloudflare:

```bash
docker logs cloudflared | grep trycloudflare.com
```

Look for a line like:
`+  Your quick tunnel has been created! Visit it at https://random-words-here.trycloudflare.com`

### 5. Verify the Connection

Once the model is pulled, you can check available models through the local proxy or the public tunnel:

```bash
# Local
curl -H "Authorization: Bearer your_secure_random_string_here" http://localhost:8080/api/tags

# Remote (via Cloudflare)
curl -H "Authorization: Bearer your_secure_random_string_here" https://your-random-url.trycloudflare.com/api/tags
```

## Usage

### Using the API

To interact with the Ollama API, include the `Authorization` header in your requests.

**Example: Generate a completion**

```bash
curl http://localhost:8080/api/generate -d '{
  "model": "granite3.3:2b",
  "prompt": "Explain quantum physics in one sentence.",
  "stream": false
}' -H "Authorization: Bearer your_secure_random_string_here"
```

### GPU Support (Optional)

If you have an NVIDIA GPU and want to use it for acceleration:

1. Install the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html).
2. Uncomment the `deploy` section in `docker-compose.yaml` under the `ollama` service.
3. Restart the containers: `docker compose up -d`.

## Project Structure

- `docker-compose.yaml`: Service orchestration.
- `nginx.conf`: OpenResty configuration with Lua authentication logic.
- `.env`: Environment variables (contains your secret key).
- `.gitignore`: Files to be excluded from version control.
