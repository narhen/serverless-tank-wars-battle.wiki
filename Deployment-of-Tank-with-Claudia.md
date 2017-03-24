# In general this is what we want
```    
    runBashCommand("npm run start")
    while (!battleWon()) {
      editCode(file = "tank.js")
      runBashCommand("npm run deploy")
    }
```


# Install first-time
`npm run start`

# Deploy new version
`npm run deploy`