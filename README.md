# Metadata Service for File Sync

The Merkle Tree File Sync System is a robust and efficient solution designed to synchronize files seamlessly. By leveraging Merkle Trees for state management, permanent S3 URLs for reliable file access, and real-time file monitoring, this system ensures data consistency, security, and scalability. This documentation provides a comprehensive overview of the system, detailing its architecture, functionality, setup process, and key features.

## System Architecture

The system is designed with a client-server architecture, utilizing modern technologies to ensure scalability and reliability.  Below is a detailed breakdown of the architecture:

- Client: A Node.js application that monitors a local directory for changes, builds a Merkle Tree, and syncs with the server.

- Server: A Node.js/Express.js API that manages file uploads, metadata storage, and Merkle Tree synchronization.

- Storage: MinIO, an S3-compatible object storage system, stores files with permanent keys.

- Database: PostgreSQL stores user accounts, file metadata, and Merkle Tree states.

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/archi1.drawio.svg)

## How the System Works

The Merkle Tree File Sync System operates by combining a client-side file watcher, a Merkle Tree for state management, and a server-side API with S3-compatible storage. Hereâ€™s a high-level overview of the workflow:

1. **File Detection and Hashing**: A client-side file watcher (using Chokidar) monitors a designated directory for changes (e.g., file creation, modification, or deletion). When a change is detected, the system calculates a SHA-256 hash for the affected file and gathers metadata such as file path, size, and MIME type.

2. **Merkle Tree Updates**: Each file is represented as a leaf node in a Merkle Tree, a hierarchical data structure that efficiently tracks file states. The tree is updated with the fileâ€™s metadata and hash, and a new root hash is calculated to represent the entire directoryâ€™s state.

3. **File Upload and Storage**: Modified or new files are queued for upload to a MinIO S3-compatible storage bucket. The server generates a permanent key for each file, which is stored in a PostgreSQL database along with metadata. Instead of storing temporary URLs, the system generates fresh presigned URLs on-demand, ensuring reliable access without expiration issues.

4. **Synchronization Across Devices**: Each device maintains its own Merkle Tree, which is periodically synced with the server. By comparing root hashes and tree structures, the system identifies differences (e.g., new, modified, or deleted files) and synchronizes them across all devices, ensuring consistency.

This approach minimizes data transfer by only syncing changed files, ensures data integrity through hashing, and provides secure, on-demand file access via permanent S3 URLs.

## Merkle Tree Structure & Functionality

The Merkle Tree is a binary tree used to efficiently track and compare file states across devices. Each file is represented as a leaf node, and parent nodes aggregate hashes to form a root hash representing the entire directory state.

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image-4.png)

The merkle tree will be created based on the `sync-file` directory files and directory structure.

### Leaf Node Structure

Each leaf node contains comprehensive metadata for a file, stored in JSON format:

```json
{
  "file_path": "documents/notes.txt",
  "filename": "notes.txt",
  "local_url": "/path-to-file/notes.txt",
  "s3_url": "presigned-url-here",
  "hash": "sha256:a1b2c3d4...",
  "size": 2048,
  "timestamp": "2025-07-27T12:00:00.000Z",
  "mime_type": "text/plain"
}
``` 

## Complete File Workflow

The file synchronization process is streamlined to ensure reliability and efficiency. Below is the workflow for a file creation or modification:

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image-15.png)

1. **File Detection**: The file watcher detects a change and calculates the fileâ€™s SHA-256 hash and metadata.
2. **Merkle Tree Update**: The fileâ€™s metadata is added to the Merkle Tree, initially with a null S3 URL.
3. **Upload Queue**: The file is queued for upload to the MinIO server.
4. **Server Upload**: The file is uploaded to MinIO, and metadata is stored in PostgreSQL. A permanent key is generated.
5. **URL Update**: The server returns a presigned URL, which is updated in the Merkle Tree.
6. **Synchronization**: The updated tree is synced to the server, and other devices are notified of changes.

This workflow ensures that changes are propagated efficiently and reliably across all devices.

## File upload sequence diagram

Here is how the system handle file upload to remote server.

![](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/seq2.drawio.svg)

## Database Schema

The system uses a PostgreSQL database to store user accounts, file metadata, and Merkle Tree states. 


![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/db-schema.png)

Below are the key tables:

### **1. Users Table**

Stores user account information for authentication and file isolation.

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  username VARCHAR(255) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### **2. Files Table**
Stores metadata for each file, including its permanent MinIO key.

```sql
CREATE TABLE files (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id),
  filename VARCHAR(255) NOT NULL,
  file_path TEXT NOT NULL,
  file_size INTEGER NOT NULL,
  file_hash VARCHAR(64) NOT NULL,
  mime_type VARCHAR(100),
  minio_key TEXT NOT NULL,
  local_url TEXT,
  upload_status VARCHAR(50) DEFAULT 'completed',
  status VARCHAR(20) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### **3. Merkle Trees Table**

Stores the state of each deviceâ€™s Merkle Tree for synchronization.

```sql
CREATE TABLE merkle_trees (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id),
  device_id VARCHAR(255) NOT NULL,
  root_hash VARCHAR(64),
  tree_data JSONB NOT NULL,
  version INTEGER DEFAULT 1,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## API Endpoints

The server exposes RESTful API endpoints for authentication, file operations, and Merkle Tree management. All endpoints require JWT authentication unless specified otherwise.

### Authentication
- `POST /api/auth/register`: Creates a new user account.
- `POST /api/auth/login`: Authenticates a user and returns a JWT token.
- `GET /api/auth/me`: Retrieves the authenticated userâ€™s information.

### File Operations
- `POST /api/files/upload`: Uploads a file with metadata to MinIO.
- `GET /api/files`: Lists all files for the authenticated user.
- `GET /api/files/:id/download`: Generates a presigned URL for downloading a file.
- `GET /api/files/:id/url`: Generates a fresh presigned URL for file access.
- `DELETE /api/files/:id`: Deletes a file by its ID.
- `DELETE /api/files/hash/:hash`: Deletes a file by its hash (used for sync).

### Merkle Tree Management
- `POST /api/merkle/update`: Updates a deviceâ€™s Merkle Tree state.
- `POST /api/merkle/diff`: Compares a local tree with the serverâ€™s to identify differences.
- `GET /api/merkle/tree`: Retrieves a deviceâ€™s Merkle Tree.
- `GET /api/merkle/devices`: Lists all devices for the authenticated user.

### System Health
- `GET /health`: Checks the serverâ€™s health status (no authentication required).

## AWS Infrastructure Architecture

The infrastructure setup will utilize **a single EC2 instance** within an AWS Virtual Private Cloud (VPC). It will run the server, Postgres database and MinIO.

![](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/aws.drawio.svg)

The infrastructure includes:

#### 1. **VPC and Networking**

* **VPC**: Creates a Virtual Private Cloud with CIDR `10.0.0.0/16`.
* **Public Subnet**: A subnet in AZ `ap-southeast-1a` with public IPs on launch (`10.0.1.0/24`).
* **Internet Gateway (IGW)**: Enables outbound internet access.
* **Route Table**: Adds route `0.0.0.0/0` via IGW and associates it with the public subnet.

#### 2. **Security Groups** (Virtual firewalls for EC2)

| **Security Group**   | **Purpose**                             | **Ingress Rules**                                              | **Egress Rules**           |
| -------------------- | --------------------------------------- | -------------------------------------------------------------- | -------------------------- |
| `sshSecurityGroup`   | Allow SSH access from anywhere          | TCP port **22** from `0.0.0.0/0`                               | All traffic to `0.0.0.0/0` |
| `apiSecurityGroup`   | Public access to API server (port 3000) | TCP port **3000** from `0.0.0.0/0`                             | All traffic to `0.0.0.0/0` |
| `dbSecurityGroup`    | Postgres access within subnet only      | TCP port **5432** from `10.0.1.0/24`                           | All traffic to `0.0.0.0/0` |
| `minioSecurityGroup` | MinIO public API & internal console     | TCP **9000** from `0.0.0.0/0`, TCP **9001** from `10.0.1.0/24` | All traffic to `0.0.0.0/0` |


#### 3. **Instances Created**

* **API Server (`apiInstance`):**

    Uses `sshSecurityGroup` and `apiSecurityGroup`.

* **Postgres DB (`dbInstance`):**
    
    Uses `sshSecurityGroup` and `dbSecurityGroup` and runs Postgres with internal-only access.

* **MinIO Storage (`minioInstance`):**

    Uses `sshSecurityGroup` and `minioSecurityGroup`. Serves object storage on ports 9000 (public) and 9001 (internal).


## **Environment Setup for Infrastructure Provisioning**

This section provides step-by-step instructions for provisioning the AWS infrastructure using the **AWS CLI** and **Pulumi js**, a modern infrastructure-as-code tool.

### Configure AWS CLI

The AWS CLI is a command-line tool that allows you to interact with AWS services programmatically. It simplifies provisioning resources, such as EC2 instances and load balancers, which are required to host our database cluster and application server. Lets configure the AWS CLI.

```bash
aws configure
```

- `AWS Access Key ID:` Your access key to authenticate AWS API requests.
- `AWS Secret Access Key:` A secret key associated with your access key.
- `Default region:` The AWS region in which you want to provision your resources (ap-southeast-1).
- `Default output format:` You can choose the output format (JSON, text, table).

> Get your access key and secret access key from `Poridhi's lab` account by generating AWS credentials.

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/5531a4d3dd2cff9d69f6ad16d0562ff9c2b07525/System%20Design%20Labs%20Using%20AWS/Lab%2006/images/image-4.png)


### Provisioning Compute Resources

**1. Create a Directory for Your Infrastructure**

Before starting, itâ€™s best to create a dedicated directory for the infrastructure files:

```bash
mkdir file-sync-infra
cd file-sync-infra
```

**2. Initialize a New Pulumi js Project**

First login to Pulumi by running the command in the terminal. You will require a **token** to login. You can get the token from the Pulumi website.

```bash
pulumi login
```

After login, run the following command to initialize a new Pulumi project:

```bash
pulumi new aws-javascript
```

You will be prompted for:
- **Project name**: Use the default or specify a name (e.g., `file-sync-infra`).
- **AWS region**: Set to `ap-southeast-1`.
- Other options: Use defaults unless specific customization is needed.

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image.png)

**3. Update the `index.js` file:**

Replace the contents of the `index.js` file in the Pulumi project directory with the following code to provision the AWS infrastructure:

```js
"use strict";
const aws = require("@pulumi/aws");

// Create a VPC
const vpc = new aws.ec2.Vpc("my-vpc", {
    cidrBlock: "10.0.0.0/16",
    tags: {
        Name: "my-vpc",
    },
});

// Create a public subnet
const publicSubnet = new aws.ec2.Subnet("public-subnet", {
    vpcId: vpc.id,
    cidrBlock: "10.0.1.0/24",
    availabilityZone: "ap-southeast-1a",
    mapPublicIpOnLaunch: true,
    tags: {
        Name: "public-subnet",
    },
});

// Create an Internet Gateway
const igw = new aws.ec2.InternetGateway("internet-gateway", {
    vpcId: vpc.id,
    tags: {
        Name: "igw",
    },
});

// Create a route table
const publicRouteTable = new aws.ec2.RouteTable("public-route-table", {
    vpcId: vpc.id,
    tags: {
        Name: "rt-public",
    },
});

// Create a route in the route table for the Internet Gateway
const route = new aws.ec2.Route("igw-route", {
    routeTableId: publicRouteTable.id,
    destinationCidrBlock: "0.0.0.0/0",
    gatewayId: igw.id,
});

// Associate the route table with the public subnet
const routeTableAssociation = new aws.ec2.RouteTableAssociation("public-route-table-association", {
    subnetId: publicSubnet.id,
    routeTableId: publicRouteTable.id,
});

// Security Groups
// Common security group allowing SSH access
const sshSecurityGroup = new aws.ec2.SecurityGroup("ssh-secgrp", {
    vpcId: vpc.id,
    description: "Enable SSH access",
    ingress: [{
        protocol: "tcp",
        fromPort: 22,
        toPort: 22,
        cidrBlocks: ["0.0.0.0/0"],
    }],
    egress: [{
        protocol: "-1",
        fromPort: 0,
        toPort: 0,
        cidrBlocks: ["0.0.0.0/0"],
    }],
    tags: {
        Name: "ssh-security-group",
    },
});

// API Server Security Group
const apiSecurityGroup = new aws.ec2.SecurityGroup("api-secgrp", {
    vpcId: vpc.id,
    description: "Enable API access",
    ingress: [{
        protocol: "tcp",
        fromPort: 3000,
        toPort: 3000,
        cidrBlocks: ["0.0.0.0/0"],
    }],
    egress: [{
        protocol: "-1",
        fromPort: 0,
        toPort: 0,
        cidrBlocks: ["0.0.0.0/0"],
    }],
    tags: {
        Name: "api-security-group",
    },
});

// Postgres Security Group
const dbSecurityGroup = new aws.ec2.SecurityGroup("db-secgrp", {
    vpcId: vpc.id,
    description: "Enable Postgres access",
    ingress: [{
        protocol: "tcp",
        fromPort: 5432,
        toPort: 5432,
        cidrBlocks: ["10.0.1.0/24"],
    }],
    egress: [{
        protocol: "-1",
        fromPort: 0,
        toPort: 0,
        cidrBlocks: ["0.0.0.0/0"],
    }],
    tags: {
        Name: "db-security-group",
    },
});

// MinIO Security Group
const minioSecurityGroup = new aws.ec2.SecurityGroup("minio-secgrp", {
    vpcId: vpc.id,
    description: "Enable MinIO access",
    ingress: [
        {
            protocol: "tcp",
            fromPort: 9000,
            toPort: 9000,
            cidrBlocks: ["0.0.0.0/0"],
        },
        {
            protocol: "tcp",
            fromPort: 9001,
            toPort: 9001,
            cidrBlocks: ["10.0.1.0/24"],
        }
    ],
    egress: [{
        protocol: "-1",
        fromPort: 0,
        toPort: 0,
        cidrBlocks: ["0.0.0.0/0"],
    }],
    tags: {
        Name: "minio-security-group",
    },
});

// Use the specified Ubuntu 24.04 LTS AMI
const amiId = "ami-060e277c0d4cce553";

// Create API Server EC2 instance
const apiInstance = new aws.ec2.Instance("api-instance", {
    instanceType: "t2.micro",
    vpcSecurityGroupIds: [sshSecurityGroup.id, apiSecurityGroup.id],
    ami: amiId,
    subnetId: publicSubnet.id,
    keyName: "MyKeyPair",
    associatePublicIpAddress: true,
    userData: `#!/bin/bash
    sudo apt update
    sudo apt install -y docker.io docker-compose npm
    sudo systemctl enable docker
    sudo systemctl start docker
    sudo hostnamectl set-hostname api-server
    `,
    tags: {
        Name: "api-server",
    },
});

// Create PostgresDB EC2 instance
const dbInstance = new aws.ec2.Instance("db-instance", {
    instanceType: "t2.micro",
    vpcSecurityGroupIds: [sshSecurityGroup.id, dbSecurityGroup.id],
    ami: amiId,
    subnetId: publicSubnet.id,
    keyName: "MyKeyPair",
    associatePublicIpAddress: true,
    userData: `#!/bin/bash
    sudo apt update
    sudo apt install -y docker.io docker-compose
    sudo systemctl enable docker
    sudo systemctl start docker
    sudo hostnamectl set-hostname postgres-db
    `,
    tags: {
        Name: "postgres-db",
    },
});

// Create MinIO EC2 instance
const minioInstance = new aws.ec2.Instance("minio-instance", {
    instanceType: "t2.micro",
    vpcSecurityGroupIds: [sshSecurityGroup.id, minioSecurityGroup.id],
    ami: amiId,
    subnetId: publicSubnet.id,
    keyName: "MyKeyPair",
    associatePublicIpAddress: true,
    userData: `#!/bin/bash
    sudo apt update
    sudo apt install -y docker.io docker-compose
    sudo systemctl enable docker
    sudo systemctl start docker
    sudo hostnamectl set-hostname minio-server
    `,
    tags: {
        Name: "minio-storage",
    },
});

// Export outputs
exports.vpcId = vpc.id;
exports.publicSubnetId = publicSubnet.id;
exports.igwId = igw.id;
exports.publicRouteTableId = publicRouteTable.id;

exports.apiInstanceId = apiInstance.id;
exports.apiInstancePublicIp = apiInstance.publicIp;
exports.apiInstancePrivateIp = apiInstance.privateIp;

exports.dbInstanceId = dbInstance.id;
exports.dbInstancePublicIp = dbInstance.publicIp;
exports.dbInstancePrivateIp = dbInstance.privateIp;

exports.minioInstanceId = minioInstance.id;
exports.minioInstancePublicIp = minioInstance.publicIp;
exports.minioInstancePrivateIp = minioInstance.privateIp;
```

**4. Create a Key Pair:**

Run the following command to create a new key pair:

```bash
aws ec2 create-key-pair --key-name MyKeyPair --query 'KeyMaterial' --output text > MyKeyPair.pem
```
**5. Set File Permissions:**

```bash
chmod 400 MyKeyPair.pem
```

Now run the following command to provision the resources:


```bash
pulumi up --yes
```

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image-1.png)


## SSH into the Remote Instances

To simplify and organize SSH connections to your instances, create or update the SSH config file `(~/.ssh/config)` with the following entries:

```bash
Host api-server
    HostName <API_SERVER_PUBLIC_IP>
   User ubuntu
    IdentityFile ~/.ssh/MyKeyPair.pem

Host postgres-db
    HostName <POSTGRES_DB_PUBLIC_IP>
    User ubuntu
    IdentityFile ~/.ssh/MyKeyPair.pem

Host minio-server
    HostName <MINIO_SERVER_PUBLIC_IP>
    User ubuntu
    IdentityFile ~/.ssh/MyKeyPair.pem 
```

> Make sure to update the IP's.

You can now SSH using short names:


```bash
ssh api-server
ssh postgres-db
ssh minio-server
```

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image-16.png)


## Project Setup

We will run our client in Poridhi's VM and setup our API server and Database in the AWS EC2 instance.

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/final.drawio.svg)

## Database Setup

In this setup, both the PostgreSQL database and MinIO object storage server are deployed as Docker containers using docker-compose. This simplifies service management and ensures a consistent runtime environment across instances.


### Postgres database

We use PostgreSQL as the relational database for storing metadata and application-related information.

Create a file named `docker-compose.yml` with the following content to deploy the PostgreSQL container.

```yml
version: '3.8'

services:
  postgres:
    image: postgres:15
    container_name: filesync-postgres
    environment:
      POSTGRES_DB: filesync
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d filesync"]
      interval: 5s
      timeout: 5s
      retries: 5
    restart: unless-stopped

volumes:
  postgres_data:
    driver: local
```

> This configuration ensures that even if the container restarts, your data remains intact through the postgres_data volume.


### MinIO Storage

Create another `docker-compose.yml` file or add the following service definition to run MinIO:


```yml
version: '3.8'

services:
  minio:
    image: minio/minio:latest
    container_name: filesync-minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports:
      - "9000:9000"   # API
      - "9001:9001"   # Console
    volumes:
      - minio_data:/data
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/minio/health/live"]
      interval: 30s
      timeout: 20s
      retries: 3
    restart: unless-stopped

volumes:
  minio_data:
    driver: local
```


Now, Run the following command in the both instances. 

```bash
docker-compose up -d
```
This command starts:
- **PostgreSQL** on port 5432.
- **MinIO** on port 9000 (with the console on port 9001).


Check the container status on each instances. 


![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image-2.png)


After deployment, you can access the MinIO web console by visiting `http://<MINIO_PUBLIC_IP>:9001` and logging in with the minioadmin credentials.

> Deploying storage or databases on a public instance is not recommended. However, it is acceptable for demonstration purposes.

## Server Setup

The server is responsible for handling API requests, storing metadata in a PostgreSQL database, and managing file objects in MinIO (an S3-compatible object storage). These services work together to ensure seamless file synchronization.

First clone the repository:

```bash
git clone https://github.com/poridhioss/File_sync_Server.git
cd Server
```

### 1. Configure Environment Variables

Navigate to the `Server/` directory and update the `.env` file with the following content. Update the IP addresses based on your infrastructure:


```bash
NODE_ENV=development
PORT=3000

# Database
DB_HOST=<POSTGRES_DB_PRIVATE_IP>
DB_PORT=5432
DB_NAME=filesync
DB_USER=postgres
DB_PASSWORD=password

# MinIO
MINIO_ENDPOINT=<MINIO_PUBLIC_IP>
MINIO_PORT=9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
MINIO_BUCKET=filesync-bucket
MINIO_USE_SSL=false

# JWT
JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRES_IN=24h
```

### 2. Start Server

Execute the following commands to install dependencies, apply database migrations, and start the server:


```bash
cd Server
npm install
npm run migrate
npm start
```

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image-3.png)
![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image-5.png)


## Client Setup

The client is designed to run on a local machine or Poridhi's VM, where it watches a folder **(e.g., sync-folder)** for file changes. It synchronizes the changes with the remote server using the exposed REST API.

```bash
git clone https://github.com/poridhioss/File_sync_Client.git
cd Client
```

### Configure Client .env

Update the .env file's `API_BASE_URL` variable.

```bash
API_BASE_URL=http://<API_SERVER_PUBLIC_IP>:3000/api
USER_EMAIL=test@example.com
USER_PASSWORD=password123
WATCH_DIRECTORY=./sync-folder
DEVICE_ID=laptop-001
SYNC_INTERVAL=30000
```


### Start Client

Run the following commands:

```bash
cd Client
npm install
npm start
```

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image-6.png)

Upon successful start, the client will monitor the sync-folder and communicate with the server via the API.


## Testing

After running the client, we can see there's a merkle tree generated with `roothash: null`, as there are no files in the `sync-folder` directory.


![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image-7.png)


Now create a file in the directory and check if the file is being handled correctly according to the system.

1. Start the client (`npm start` in the `Client` directory).
2. Verify that the client generates a Merkle Tree with a `null` root hash if the `sync-folder` directory is empty.
3. Create a test file (e.g., `test.txt`) in the `sync-folder` directory.
4. Observe the client logs to confirm:
   - The file watcher detects the new file.
   - The Merkle Tree is updated with the fileâ€™s metadata.
   - The file is uploaded to MinIO.
   - The Merkle Treeâ€™s leaf node is updated with the S3 presigned URL.

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image-8.png)


## API Testing

Testing the API ensures that all components function as expected. Below are example `curl` commands for key endpoints. Ensure the server is running on `http://<PUBLIC_IP>:3000` and a valid JWT token is obtained from the login endpoint.

### Authentication Testing

#### 1. Register User

Create a user account using the registration endpoint:

```bash
curl -X POST http://<PUBLIC_IP>:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }' | jq
```

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image-9.png)

> This registers a new user with the given email and password.

#### 2. Login User


Authenticate the user and receive a JWT token for secured operations:

```bash
curl -X POST http://<PUBLIC_IP>:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }' | jq
```

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image-10.png)

After a successful login, extract the token from the response and store it in a shell variable:

```bash
TOKEN="YOUR_JWT_TOKEN"
```

> Replace "YOUR_JWT_TOKEN" with the actual token received in the response.

#### 3. Get User Info

Fetch the currently logged-in user's details using the JWT token:

```bash
curl -X GET http://<PUBLIC_IP>:3000/api/auth/me \
  -H "Authorization: Bearer $TOKEN" | jq
```

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image-11.png)

curl -X GET http://13.228.77.229:3000/api/auth/me \
  -H "Authorization: Bearer $TOKEN" | jq

### File Operations Testing

#### 1. Upload File

Send a file to the backend server with associated metadata (path and local sync reference):

```bash
curl -X POST http://<PUBLIC_IP>:3000/api/files/upload \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -F "file=@./test-file.txt" \
  -F "file_path=documents/test-file.txt" \
  -F "local_url=/home/user/sync-folder/documents/test-file.txt"
```

> Make sure the file test-file.txt exists in your local directory.

#### 2. List Files

View all files that have been uploaded by the authenticated user:

```bash
curl -X GET http://<PUBLIC_IP>:3000/api/files \
  -H "Authorization: Bearer $TOKEN" | jq
```

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image-12.png)


#### 3. Delete File by ID

```bash
curl -X DELETE http://<PUBLIC_IP>:3000/api/files/{FILE_ID} \
  -H "Authorization: Bearer $TOKEN"
```

#### 4. Get Presigned Download URL

Retrieve the S3-compatible URL to download a file by its ID:

```bash
curl -X GET http://<PUBLIC_IP>:3000/api/files/<FILE_ID>/download \
  -H "Authorization: Bearer $TOKEN"
```

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image-13.png)

#### 5. Download files from S3


Once you have retrieved the pre-signed download URL from the /download endpoint, you can directly download the file using:

```bash
curl -o <file_name> "<download_url>"
```

> Replace <file_name> with your desired local filename and <download_url> with the actual link returned from the API.

![alt text](https://raw.githubusercontent.com/poridhiEng/lab-asset/1a1d72160aa9614dbc0c846dc05102d9eeefc2ba/Metadata%20Service%20For%20File%C2%A0Sync/lab%2002/images/image-14.png)

## Conclusion

The Merkle Tree File Sync System provides a modern, scalable, and secure solution for multi-device file synchronization. By leveraging Merkle Trees for efficient change detection, permanent S3 URLs for reliable access, and real-time monitoring for seamless updates, it offers a robust alternative to traditional file sync solutions.