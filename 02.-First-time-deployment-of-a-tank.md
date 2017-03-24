## 1. Prerequisites
* Learn how to use a computer
* Install your favourite text-editor
* Install NPM
    * Windows: http://blog.teamtreehouse.com/install-node-js-npm-windows
    * Linux: https://nodejs.org/en/download/package-manager/
    * Mac: `brew install npm`
* Install GIT

## 2. Get the code
```
git clone https://github.com/narhen/serverless-tank-wars-battle.git
cd serverless-tank-wars-battle/my-tank/
```

## 3. Make it _your_ tank
* Change `name` in package.json to your team-name (can only contain letters, digits and hyphens).
* Change `description` in package.json to a description of your team
* Change `name` in api.js to the name of your tank
* Change `owner` in api.js your team name

## 3. Build the code
In the directory `serverless-tank-wars-battle/my-tank` run `npm install`

## 4. Create deployment package
This is as easy as creating a zip-file of the folder containing the following files:
* api.js
* node_modules/
* package.json
* tank.js

Example: 
```
    >> ls
    api.js              node_modules          package.json          tank.js
    >> zip -r my-tank.zip .
    >> ls
    api.js              my-tank.zip           node_modules          package.json          tank.js
    >>
```    

## 5. Log in to the AWS Console
* Log in to the AWS Console at `https://991652333082.signin.aws.amazon.com/console`
* The account-id and credentials will be handed to you at the workshop.
* In the top right corner, select region `EU (Frankfurt)`. This is the same as `eu-central-1`

## 6. Create a lambda function
1. Find the AWS Service called `Lambda`
2. Click on `Create a Lambda function`
3. Select the `Blank Function` 
4. Click `Next`
5. Configure your Lambda:
    * **Name**: `The name of your tank (team-name)`
    * **Description**: `Your teams description`
    * **Runtime**: `Node.js 4.3`
    * **Code entry type**: `Upload a .ZIP file`
    * Upload the zip-file we created in section 4. Create deployment package
    * _No environment variables_
    * **Handler**: `api.proxyRouter`
    * **Role**: Should be set to `Choose an existing role`
    * **Existing role**: `cloud-ws`
6. Click `Next`
7. Click `Create function`
8. We're done!
    
    

## 7. Create the API Gateway
1. Find the AWS Service called `API Gateway`
2. Click on `Create API`
    * Select `New API`
    * **API name**: `<The name of your tank> API`
    * **Description**: `A meaningful description`
3. Setup the `/info`-endpoint
    * Select `Actions` -> `Create Resource`:
        * **Configure as proxy resource**: `Unchecked`
        * **Resource Name**: `info`
        * **Resource Path**: `/info`
        * **Enable API Gateway CORS**: `Checked`
        * Click `Create Resource`
    * Select the `/info`-endpoint in the list of endpoints
    * Select `Actions` -> `Create Method`
        * Select `GET`
        * Click on the "check"-sign
        * **Integration type**: `Lambda Function`
        * **Use Lambda Proxy integration**: `Checked`
        * **Lambda Region**: `eu-central-1`
        * **Lambda Function**: `Name of the lambda function you created in section 6.5`
        * Click `Save`
        * Click `OK` when asked about giving API Gateway access to your Lambda function
4. Setup the `/command`-endpoint
    * Select the `/`-endpoint in the list of endpoints
    * Select `Actions` -> `Create Resource`:
        * **Configure as proxy resource**: `Unchecked`
        * **Resource Name**: `command`
        * **Resource Path**: `/command`
        * **Enable API Gateway CORS**: `Checked`
        * Click `Create Resource`
    * Select the `/command`-endpoint in the list of endpoints
    * Select `Actions` -> `Create Method`
        * Select `POST`
        * Click on the "check"-sign
        * **Integration type**: `Lambda Function`
        * **Use Lambda Proxy integration**: `Checked`
        * **Lambda Region**: `eu-central-1`
        * **Lambda Function**: `Name of the lambda function you created in section 6.5`
        * Click `Save`
        * Click `OK` when asked about giving API Gateway access to your Lambda function
5. Deploy your API
    * Select `Actions` -> `Deploy API`
        * **Deployment stage**: `[New Stage]`
        * **Stage name**: `dev`
        * **Stage description**: `A meaningful description for the deployment stage`
        * **Deployment description**: `A meaningful description for the deployment`
        * Click `Deploy`
        * Save the url displayed on top (This url can also be found on the `Dashboard` of your function)
        

## 8. Battle away
* Go to https://tankwars.serverless.camp
* `Run a match`
* Paste your url into one of the tank
* Select `New match`

## 9. Delete your tank
* Log in to the AWS Console and find the `API Gateway service`
* Select your API
* Click `Actions` -> `Delete API`
* For verification enter the name of your api and click `Delete API`
* Find the service `Lambda`
* Select your lambda function
* Click `Actions` -> `Delete Function`
* Click `Delete`