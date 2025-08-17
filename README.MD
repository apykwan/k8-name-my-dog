## Node.js Web App

The web application is a Node.js server connecting to MongoDB.  

- **Docker Image Used**: `nanajanashia/k8s-demo-app:v1.0`  
- **Container Port**: `3000`  
- **Environment Variables**:  

  - `USER_NAME` → from secret  
  - `USER_PWD` → from secret  
  - `DB_URL` → from ConfigMap (`mongo-service:27017`)  

> Note: The Node.js app reads environment variables by name, so they must match what the code expects.