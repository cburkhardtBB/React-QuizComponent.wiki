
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
4. Open any of the endpoints and start by configuring Presets. (_example shows endpoint: activity-gaurdian-link_)

**Locate Presets in the UI of Postman:**
<img width="917" alt="Screen Shot 2020-03-31 at 2 43 02 PM" src="https://user-images.githubusercontent.com/31424007/77991936-01a70880-7360-11ea-8c74-a538275c1a5c.png">

**Click on Presets and select Manage Presets:**
<img width="920" alt="Screen Shot 2020-03-31 at 2 43 36 PM" src="https://user-images.githubusercontent.com/31424007/77991934-0075db80-7360-11ea-9ffa-d0dec84683a3.png">

**Click on Add button to Make a New Preset:**
<img width="722" alt="Screen Shot 2020-03-31 at 2 43 15 PM" src="https://user-images.githubusercontent.com/31424007/77992157-77ab6f80-7360-11ea-9c60-6de2aff26f2f.png">

**1. Name the Preset in the _Header Preset Name_ field something like:`Sentral Headers`**

**2. Add required Key/Value pairs:**

<img width="718" alt="Screen Shot 2020-03-31 at 2 43 22 PM" src="https://user-images.githubusercontent.com/31424007/77992153-75491580-7360-11ea-938a-1b813e666a70.png">

Key/Value pairs can be obtained from the project lead. They are in the following format:
```
Key: X-API-TENANT, Value: ***********
Key: X-API-KEY, Value: ********************
```