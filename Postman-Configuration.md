
## Postman
Postman files can be generated from the Caulfield API Service by executing commands in the README document.

_**Repository Name:**_ [cgs-caulfield-api](https://github.com/x-team/cgs-caulfield-api)

Using Postman is not as straight-forward as it seems in the README. There are a couple of steps you need to take to get going.
1. Run all the commands in the README file in order to generate the files that are needed for the schema
2. run command: `yarn sentral:postman` to generate the Postman collection. Files will be generated here:
```
# Sentral Schema and Postman Collection
src/provider/sentral/SentralAPI.json
src/provider/sentral/collection.json
```
3. Import the collection to Postman from `src/provider/sentral/collection.json`
4. Open any of the endpoints and start by configuring Presets. 

## Configuring Presets
_Example below shows endpoint: activity-gaurdian-link, but any endpoint can be used._

**Locate Presets in the Headers section of the UI in Postman:**
<img width="917" alt="Screen Shot 2020-03-31 at 2 43 02 PM" src="https://user-images.githubusercontent.com/31424007/77991936-01a70880-7360-11ea-8c74-a538275c1a5c.png">

&nbsp;

**Click on Presets and select Manage Presets:**
<img width="920" alt="Screen Shot 2020-03-31 at 2 43 36 PM" src="https://user-images.githubusercontent.com/31424007/77991934-0075db80-7360-11ea-9ffa-d0dec84683a3.png">

&nbsp;

**Click on Add button to Make a New Preset:**
<img width="722" alt="Screen Shot 2020-03-31 at 2 43 15 PM" src="https://user-images.githubusercontent.com/31424007/77992157-77ab6f80-7360-11ea-9c60-6de2aff26f2f.png">

&nbsp;


**1. Name the Preset `Sentral Headers` in the input box where it says _Header Preset Name_**

**2. Add required Key/Value pairs:**

<img width="718" alt="Screen Shot 2020-03-31 at 2 43 22 PM" src="https://user-images.githubusercontent.com/31424007/77992153-75491580-7360-11ea-938a-1b813e666a70.png">

Key/Value pairs can be obtained from the project lead. They are in the following format:
```
Key: X-API-TENANT, Value: ***********
Key: X-API-KEY, Value: ********************
```
&nbsp;


**Once you have added the Key/Value pairs, the screen should look like below:**

**Click the Update button**

<img width="717" alt="Screen Shot 2020-03-31 at 3 12 30 PM" src="https://user-images.githubusercontent.com/31424007/77993218-9e6aa580-7362-11ea-89ba-05620d17e033.png">

&nbsp;

**Now you can use the Presets to set the Headers on all endpoints. Select Presets -> Sentral Headers**

<img width="1186" alt="Screen Shot 2020-03-31 at 3 18 51 PM" src="https://user-images.githubusercontent.com/31424007/77993438-22249200-7363-11ea-9ce4-06a56fad489c.png">

&nbsp;

**The headers will be automatically populated with the Sentral Headers needed to make requests.**

<img width="916" alt="Screen Shot 2020-03-31 at 2 43 44 PM" src="https://user-images.githubusercontent.com/31424007/77993433-1e910b00-7363-11ea-84e7-a4a0a8bb5f4d.png">

&nbsp;

&nbsp;

🎉Make yourself a drink. You are good to go! 🎉 