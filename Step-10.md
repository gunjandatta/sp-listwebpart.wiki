[[Previous Step|Step 9]]

# Create SPFx Project

## Create the Project

Create the project folder, and navigate to it in your console. Below is the command to create the project.

```
yo @microsoft/sharepoint
```

Enter the following options:

* Solution Name: **spfx-listwebpart**
* Target Baseline: **SharePiont Online only (latest)**
* Location of Files: **Use the current folder**
* Type of Solution: **WebPart**
* Name of Web Part: **ListWebPart**
* WebPart Description: 
* Framework: **No JavaScript Framework

## Install Libraries

We will only need to install the libraries under the "dependencies" property of the package.json file, of the previous solution. Add them to the SPFx project.

```
npm i --save gd-sprest-bs
```

## Update the SPFx Configuration

TO DO

[[Next Step|Step 11]]