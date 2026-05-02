\# Scalable Image Upload Server (No Database)



\## Objective



Backend system with:



\* NGINX Load Balancer

\* Multiple Node.js backend instances

\* AWS S3 image upload

\* GitHub Actions CI pipeline

\* No database used



\---



\## Tech Stack



\* Node.js

\* Express.js

\* Multer

\* AWS SDK v3

\* NGINX

\* GitHub Actions



\---



\## Setup Instructions



\### 1. Clone Repository



```bash

git clone <your-repo-url>

cd image-upload-server

```



\---



\### 2. Install Dependencies



```bash

npm install

```



\---



\### 3. Configure Environment Variables



Create a `.env` file:



```env

PORT=3001

AWS\_REGION=ap-south-1

AWS\_ACCESS\_KEY\_ID=your\_access\_key

AWS\_SECRET\_ACCESS\_KEY=your\_secret\_key

S3\_BUCKET\_NAME=your\_bucket\_name

```



\---



\## Running the Application



\### Run Multiple Backend Instances



\*\*Terminal 1\*\*



```bash

set PORT=3001

node server.js

```



\*\*Terminal 2\*\*



```bash

set PORT=3002

node server.js

```



\---



\## NGINX Configuration



Example `nginx.conf`:



```nginx

http {

&#x20;   upstream backend\_servers {

&#x20;       server localhost:3001;

&#x20;       server localhost:3002;

&#x20;   }



&#x20;   server {

&#x20;       listen 80;



&#x20;       location / {

&#x20;           proxy\_pass http://backend\_servers;

&#x20;       }

&#x20;   }

}

```



Start NGINX:



```bash

start nginx

```



\---



\## API Usage



\### Endpoint



```

POST /upload

```



\### Example Request (curl)



```bash

curl -X POST http://localhost/upload \\

&#x20; -F "image=@test.jpg"

```



\---



\### Example Response



```json

{

&#x20; "url": "https://your-bucket.s3.amazonaws.com/filename.jpg"

}

```



\---



\## Validation Rules



\* Only JPG and PNG allowed

\* Maximum file size: 2MB



\---



\## Testing



\### 1. Upload Images



Use curl or Postman to upload multiple images.



\---



\### 2. Verify S3 Upload



\* Check your S3 bucket

\* Confirm images are stored correctly



\---



\### 3. Verify Load Balancing



Each server logs:



```bash

Handled by server on port 3001

Handled by server on port 3002

```



Send multiple requests:



```bash

for i in {1..10}; do

&#x20; curl -X POST http://localhost/upload -F "image=@test.jpg"

done

```



Requests should be distributed across both servers (round-robin).



\---



\## GitHub Actions (CI)



Workflow runs on:



\* push

\* pull\_request



Pipeline steps:



\* Install dependencies

\* Run application



The build fails if the server does not start successfully.



\---



\## Project Structure



```

image-upload-server/

│── server.js

│── .env

│── package.json

│── nginx/

│   └── nginx.conf

│── .github/

│   └── workflows/

│       └── ci.yml

│── README.md

```



\---



\## Constraints



\* No database used

\* No authentication implemented



\---



\## Future Improvements (Optional)



\* Image resizing before upload

\* Signed S3 URLs

\* Docker support

\* Deployment on cloud (EC2)



