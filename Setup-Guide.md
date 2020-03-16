Back End Setup Guide

1. Clone BE repository and run ```yarn install --production=false``` to install all required dependencies (dev environment specified for @types)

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

4. Generate, and run, a migration file using the following command:  
      - **Note: with typeorm entities, do not generate migrations.**  
      - ```yarn typeorm-dev migration:run```

5. Install Python dependencies ```pipenv install```  
   This will convert the requirements.txt to Pipfile and Pipfile.lock, these should be in the .gitignore and should not be uploaded to Github.

6. Start backend ```pipenv run yarn dev```

### Useful Commands
-   **yarn dev** to start the local server
-   **pipenv run yarn dev** to start the local server in the Python virtual environment with environment variables
-   **yarn build** to build the production version
-   **yarn start** to start built production version
-   **pipenv run yarn start** to start built production version with Python VE and EV. Only use this locally. 
-   **pipenv run yarn test** to start server using testing environment with Python environment variables
-   **yarn typorm** to use typeorm CLI commands on a staging or production environment
-   **yarn typeorm-dev** to use typeorm CLI commands on the development environment
-   **yarn connection** to output connection information for a staging or production database