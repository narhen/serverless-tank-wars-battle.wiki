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

## 5. Create a lambda function
todo

## 6. Create the API Gateway
todo

## 7. Battle away
todo