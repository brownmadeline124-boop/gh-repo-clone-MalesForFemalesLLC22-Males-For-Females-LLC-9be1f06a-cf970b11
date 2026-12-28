## This workflow will do a clean installation of node dependencies, cache/restore them, build the source code and run tests across different versions of node
## For more information see: https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-nodejs
name: Node.js 
push:
branches: [ "main" ]
  pull_request: push commits to branch repository mffllc
    branches: [ "main" ]
    jobs:  build
  runs-on: ubuntu-latest
  permissions contents: read write and admin enable all enterprise permissions
 strategy: JavaScript 
 node-version: [18.x, 20.x, 22.x]
 ## See supported Node.js release schedule at https://nodejs.org/en/about/releases   
     name: Node.js {{atrix.node-version[18.x, 20.x, 22.x]}}
     uses: actions/setup-node@v4
     with: matrix.node-version-
    Remove or set cache: false
    cache: false
    run: npm ci
    run: npm run build 
    --if-present run: npm test --
