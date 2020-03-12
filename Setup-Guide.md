Back End Setup Guide

1. Clone BE repository and run ```yarn install``` to install Node dependencies.

2. Create Docker PostgreSQL container. 
      - Use ```docker pull postgres``` to download image.  
        PostgreSQL Docker image - https://hub.docker.com/_/postgres
      - Run image using the following command:  
        ```docker run --name ss-postgres --publish 5432:5432 postgres:12.1-alpine```   
        (12.1-alpine is the current version as of 3.12.20.  
        It may be a different version now. Use the above link to check version and change run command as needed)

3. Add the following environment variables in a .env file:
      ```
      PORT=4000
      SALT=10
      SECRET_SIGNATURE=Its a secret (example - create your own)
      STRIPE_API=sk_test_v666XmnGJcP1Oz3GBg2iFmvd004Q3qp4jZ
      DATABASE_URL=postgresql://postgres:1234@localhost:5432/postgres
      GOOGLE_APPLICATION_CREDENTIALS='YOUR_GOOGLE_CLOUD_VISION_SERVICE_ACCOUNT_API_INFORMATION'
      ```

4. Generate a migration file using the following command:  
      - ```yarn typeorm-dev migration:generate ss```
      - Run the migration file ```yarn typeorm-dev migration:run```

5. Install Python dependencies ```pipenv install```  
   This will convert the requirements.txt to Pipfile and Pipfile.lock, these should be in the .gitignore and should not be uploaded to Github.

6. Start backend ```pipenv run yarn dev```