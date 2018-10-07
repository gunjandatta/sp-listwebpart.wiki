### [[Previous Step|Step 9]]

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
* Framework: **No JavaScript Framework**

## Install Libraries

We will only need to install the libraries under the "dependencies" property of the package.json file, of the previous solution. Add them to the SPFx project.

```
npm i --save gd-sprest-bs
```

## [Update the SPFx Configuration](https://gunjandatta.github.io/extras/bs/spfx)

### tsconfig.json

Currently, you will need to update the tsconfig.json configuration for the gd-sprest-bs library to build. Update the ```lib``` property under ```compilerOptions``` from ```es2015.collection``` to ```es2015```. I will look to make updates in the future to not have to do this in SPFx projects.

### config/config.json

Update the project configuration to set the gd-sprest and gd-sprest-bs library external library references, similar to the webpack configuration in the previous project. Since the gd-sprest-bs already contains the gd-sprest core library, we'll point both paths to the same file.

```
"externals": {
  "gd-sprest": {
    "path": "node_modules/gd-sprest-bs/dist/gd-sprest-bs.min.js",
    "globalName": "$REST"
  },
  "gd-sprest-bs": {
    "path": "node_modules/gd-sprest-bs/dist/gd-sprest-bs.min.js",
    "globalName": "$REST"
  }
}
```

### [[Next Step|Step 11]]