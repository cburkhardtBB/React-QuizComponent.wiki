
## Postman
Postman files can be generated from the Caulfield API Service by reading the README document.

_**Repository Name:**_ [cgs-caulfield-api](https://github.com/x-team/cgs-caulfield-api)

Using Postman is not as straight-forward as it seems in the README. There are a couple of steps you need to take to get going.
1. Run all the commands in the README file in order to generate the files that are needed for the schema
2. run command: `yarn sentral:postman` to generate the Postman collection. Files will be generated here:
```
# Sentral Schema and Postman Collection
src/provider/sentral/SentralAPI.json
src/provider/sentral/collection.json
```
3. Import the collection to Postman
4. Open any of the endpoints and start by configuring Presets. (example shows endpoint: activity-gaurdian-link)



