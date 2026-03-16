# Artifact Registry Demo 

## Prerequisites

- Google Cloud project created
- Artifact Registry API enabled
- Cloud Shell or local environment with Docker and gcloud CLI
- Appropriate IAM permissions for Artifact Registry

## 1. Configure Project
Set the active Google Cloud project

```bash
gcloud config set project PROJECT_ID
```

## 2. Store Project ID in Variable
Store the project ID for reuse in commands

```bash
export PROJECT_ID=$(gcloud config get-value project)
```

## 3. Create Repository
Create a Docker repository in Artifact Registry

```bash
gcloud artifacts repositories create demo-repo \
--repository-format=docker \
--location=europe-north1
```

## 4. Authenticate Docker
Configure Docker to push and pull images from Artifact Registry using Google Cloud credentials

```bash
gcloud auth configure-docker europe-north1-docker.pkg.dev
```

## 5. Pull Test Image

Pull a sample Docker image 

```bash
docker pull busybox:latest
```

## 6. Tag Image
Tag the image to match your Artifact Registry repository

```bash
docker tag busybox:latest europe-north1-docker.pkg.dev/$PROJECT_ID/demo-repo/busybox:test
```

Image path structure:

`europe-north1-docker.pkg.dev` - Artifact Registry service address  
`PROJECT_ID` - Google Cloud project  
`demo-repo` - repository name  
`busybox:test` - image name

## 7. Verify Local Images
```bash
docker images
```

## 8. Push Image
Push the image to Artifact Registry

```bash
docker push europe-north1-docker.pkg.dev/$PROJECT_ID/demo-repo/busybox:test
```

## 9. List Images in Repository
Verify that the image is stored in Artifact Registry

```bash
gcloud artifacts docker images list europe-north1-docker.pkg.dev/$PROJECT_ID/demo-repo
```



