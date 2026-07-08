# Deploying a Next.js + Supabase App Locally on MicroK8s

A step-by-step guide to containerizing and deploying your Next.js application (with Supabase as the database) on a local MicroK8s Kubernetes cluster.

---

## Prerequisites

Make sure you have the following installed on your local machine:

- Ubuntu 20.04+ (or any Snap-compatible Linux distro)
- Docker
- MicroK8s
- kubectl (via MicroK8s)
- Your Next.js project with Supabase configured

---

## Step 1 — Install and Configure MicroK8s

```bash
# Install MicroK8s
sudo snap install microk8s --classic

# Add your user to the microk8s group (avoid using sudo every time)
sudo usermod -aG microk8s $USER
newgrp microk8s

# Enable required addons
microk8s enable dns
microk8s enable storage
microk8s enable ingress

# Verify the cluster is running
microk8s status --wait-ready
```

Set up kubectl alias for convenience:

```bash
alias kubectl='microk8s kubectl'
```

Or use the full command `microk8s kubectl` throughout.

---

## Step 2 — Prepare Your Next.js App for Docker

### 2.1 Update `next.config.js`

Enable standalone output so Next.js bundles everything needed to run in a container:

```js
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'standalone',
}

module.exports = nextConfig
```

### 2.2 Add a Health Check API Route

Create `app/api/health/route.ts` (App Router) or `pages/api/health.ts` (Pages Router):

```ts
// app/api/health/route.ts
export async function GET() {
  return Response.json({ status: 'ok' })
}
```

```ts
// pages/api/health.ts (if using Pages Router)
import type { NextApiRequest, NextApiResponse } from 'next'

export default function handler(req: NextApiRequest, res: NextApiResponse) {
  res.status(200).json({ status: 'ok' })
}
```

### 2.3 Create a Dockerfile

In your project root, create a `Dockerfile`:

```dockerfile
# Stage 1: Install dependencies and build
FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

# Build-time env vars (NEXT_PUBLIC_* must be available at build)
ARG NEXT_PUBLIC_SUPABASE_URL
ARG NEXT_PUBLIC_SUPABASE_ANON_KEY
ENV NEXT_PUBLIC_SUPABASE_URL=$NEXT_PUBLIC_SUPABASE_URL
ENV NEXT_PUBLIC_SUPABASE_ANON_KEY=$NEXT_PUBLIC_SUPABASE_ANON_KEY

RUN npm run build

# Stage 2: Production runner
FROM node:20-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production

COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

EXPOSE 3000

CMD ["node", "server.js"]
```

### 2.4 Add a `.dockerignore`

```
node_modules
.next
.git
*.md
.env*
```

---

## Step 3 — Build the Docker Image

Build your image locally, passing your Supabase public vars as build args:

```bash
docker build \
  --build-arg NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co \
  --build-arg NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key \
  -t nextjs-app:latest .
```

### Import the Image into MicroK8s

MicroK8s uses its own container runtime (containerd), so you need to import the image directly — no registry needed for local deployments:

```bash
docker save nextjs-app:latest | microk8s ctr image import -

# Verify the image is available in MicroK8s
microk8s ctr images ls | grep nextjs-app
```

---

## Step 4 — Create Kubernetes Manifests

Create a folder to keep your K8s files organized:

```bash
mkdir k8s && cd k8s
```

### 4.1 Secret for Supabase Credentials

Create `supabase-secret.yaml` (or use the CLI):

```bash
# Using kubectl CLI (recommended — keeps secrets out of files)
microk8s kubectl create secret generic supabase-secret \
  --from-literal=NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co \
  --from-literal=NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key \
  --from-literal=SUPABASE_SERVICE_ROLE_KEY=your-service-role-key \
  --from-literal=DATABASE_URL=postgresql://postgres:password@db.xxxx.supabase.co:5432/postgres
```

> **Never commit secrets to Git.** Use the CLI approach or a secrets manager.

### 4.2 Deployment

Create `k8s/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nextjs
  labels:
    app: nextjs
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nextjs
  template:
    metadata:
      labels:
        app: nextjs
    spec:
      containers:
        - name: nextjs
          image: nextjs-app:latest
          imagePullPolicy: Never        # Use local image, don't pull from registry
          ports:
            - containerPort: 3000
          env:
            - name: NEXT_PUBLIC_SUPABASE_URL
              valueFrom:
                secretKeyRef:
                  name: supabase-secret
                  key: NEXT_PUBLIC_SUPABASE_URL
            - name: NEXT_PUBLIC_SUPABASE_ANON_KEY
              valueFrom:
                secretKeyRef:
                  name: supabase-secret
                  key: NEXT_PUBLIC_SUPABASE_ANON_KEY
            - name: SUPABASE_SERVICE_ROLE_KEY
              valueFrom:
                secretKeyRef:
                  name: supabase-secret
                  key: SUPABASE_SERVICE_ROLE_KEY
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: supabase-secret
                  key: DATABASE_URL
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          readinessProbe:
            httpGet:
              path: /api/health
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /api/health
              port: 3000
            initialDelaySeconds: 15
            periodSeconds: 10
```

> **`imagePullPolicy: Never`** is critical for local images — it tells Kubernetes not to try pulling from a remote registry.

### 4.3 Service

Create `k8s/service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nextjs-service
spec:
  selector:
    app: nextjs
  ports:
    - port: 3000
      targetPort: 3000
  type: ClusterIP
```

### 4.4 Ingress

Create `k8s/ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nextjs-ingress
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
spec:
  rules:
    - host: nextjs.local          # We'll map this to localhost below
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: nextjs-service
                port:
                  number: 3000
```

---

## Step 5 — Deploy to MicroK8s

Apply all manifests:

```bash
# From the project root
microk8s kubectl apply -f k8s/deployment.yaml
microk8s kubectl apply -f k8s/service.yaml
microk8s kubectl apply -f k8s/ingress.yaml
```

Watch the pod come up:

```bash
microk8s kubectl get pods -w
```

You should see the pod go from `Pending` → `ContainerCreating` → `Running`.

---

## Step 6 — Access the App Locally

### Option A — Via Ingress (using a local hostname)

Add an entry to your `/etc/hosts` file to resolve `nextjs.local` to your machine:

```bash
echo "127.0.0.1 nextjs.local" | sudo tee -a /etc/hosts
```

Get the ingress IP to confirm:

```bash
microk8s kubectl get ingress
```

Then open your browser at: **http://nextjs.local**

### Option B — Via Port Forwarding (quickest for testing)

```bash
microk8s kubectl port-forward svc/nextjs-service 3000:3000
```

Then open: **http://localhost:3000**

---

## Step 7 — Supabase Network Access

Since your pods are making requests to Supabase from your local machine, ensure:

1. Go to **Supabase Dashboard → Settings → Network Restrictions**
2. For local dev, allow all IPs (or whitelist your IP)
3. Use the **connection pooler** URL (port `6543`) for `DATABASE_URL` in production to avoid connection limits

---

## Useful Debug Commands

```bash
# Check pod status
microk8s kubectl get pods

# View live pod logs
microk8s kubectl logs -f deployment/nextjs

# Describe a pod (see events and errors)
microk8s kubectl describe pod <pod-name>

# Open a shell inside the running pod
microk8s kubectl exec -it <pod-name> -- /bin/sh

# Check service and ingress
microk8s kubectl get svc
microk8s kubectl get ingress

# Delete and redeploy everything
microk8s kubectl delete -f k8s/
microk8s kubectl apply -f k8s/
```

---

## Rebuilding After Code Changes

Every time you change your code, you need to rebuild and re-import the image:

```bash
# 1. Rebuild the Docker image
docker build \
  --build-arg NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co \
  --build-arg NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key \
  -t nextjs-app:latest .

# 2. Re-import into MicroK8s
docker save nextjs-app:latest | microk8s ctr image import -

# 3. Restart the deployment to pick up the new image
microk8s kubectl rollout restart deployment/nextjs

# 4. Watch the rollout
microk8s kubectl rollout status deployment/nextjs
```

---

## Project Structure Summary

```
your-nextjs-project/
├── app/
│   └── api/
│       └── health/
│           └── route.ts       ← Health check endpoint
├── Dockerfile                 ← Multi-stage Docker build
├── .dockerignore
├── next.config.js             ← output: 'standalone' required
└── k8s/
    ├── deployment.yaml        ← Pod spec + env vars
    ├── service.yaml           ← Internal ClusterIP service
    └── ingress.yaml           ← Routes external traffic in
```

---

## Environment Variable Reference

| Variable | Scope | Resolved At |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Client + Server | Build time |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Client + Server | Build time |
| `SUPABASE_SERVICE_ROLE_KEY` | Server only | Runtime |
| `DATABASE_URL` | Server only | Runtime |

> `NEXT_PUBLIC_*` variables are baked into the JavaScript bundle at build time. If they change, you must rebuild the Docker image.

---

## Architecture Overview

```
Your Browser
     ↓
http://nextjs.local (or localhost:3000)
     ↓
[MicroK8s Ingress / Port-Forward]
     ↓
[nextjs-service  :3000]
     ↓
[Next.js Pod]
  ├── Pages & UI  (frontend)
  └── /api/*      (backend API routes)
          ↓
   [Supabase Cloud]
   (external DB — no pod needed)
```
