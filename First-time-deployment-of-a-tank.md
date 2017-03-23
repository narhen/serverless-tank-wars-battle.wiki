## 1. Prerequisites
* Install NPM
    * Windows: http://blog.teamtreehouse.com/install-node-js-npm-windows
    * Linux: https://nodejs.org/en/download/package-manager/
    * Mac: `brew install npm`
* Install GIT

## 2. Get the code
`git clone git@github.com:narhen/serverless-tank-wars-battle.git`

## 3. Make it _your_ tank
* Change `name` in package.json to your team-name
* Change `description` in package.json to a description of your team

## 3. Build the code
Run `npm install`

## 4. Create deployment package
This is as easy as creating a zip-file of the folder containing the following files:
* api.js
* node_modules/
* package.json

Example: 
```
    >> ls
    api.js              node_modules          package.json
    >> zip -r my-tank.zip .
    >> ls
    api.js              my-tank.zip           node_modules          package.json
    >>
```    

## 5. Log in to the AWS Console
* Log in to the AWS Console at `https://<account-id>.signin.aws.amazon.com/console`
* The account-id and credentials will be handed to you at the workshop.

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
todo

## 8. Battle away
todo