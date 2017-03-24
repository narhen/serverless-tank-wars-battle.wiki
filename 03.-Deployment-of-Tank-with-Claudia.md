## TL;DR
```    
    runBashCommand("npm run start")
    while (!battleWon()) {
      editCode(file = "tank.js")
      runBashCommand("npm run deploy")
    }
```

## Install first-time
`npm run start`

This will create the Lambda function and the API Gateway endpoints.
The output of this shows you the url to where you can access your tank.
Additionally, some information about your tank is created in the file `claudia.json`

## Improve your tank
The logic for how your tank behaves is contained in the file `tank.js`.
This is the file you want to edit.

## Deploy new version
`npm run deploy`