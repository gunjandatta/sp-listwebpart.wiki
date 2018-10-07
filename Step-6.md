### [[Previous Step|Step 5]]

# [index.ts](https://raw.githubusercontent.com/gunjandatta/sp-listwebpart/master/src/index.ts)

The main source file will create the global variable for this project.

## Import the Project Components

```
import { Configuration } from "./cfg";
import { WebPart } from "./wp";
```

## Global Variable

We will set the global variable to the class we create.

```
/**
 * List WebPart
 */
class ListWebPart {
    // Configuration
    static Configuration = Configuration;

    // Constructor
    constructor() {
        // Create an instance of the webpart
        WebPart();
    }
}

/**
 * Global Variable
 */
window["WPList"] = ListWebPart;

// Notify SharePoint the library is loaded
window["SP"] ? window["SP"].SOD.notifyScriptLoadedAndExecuteWaitingJobs("demoListWP") : null;
```

### [[Next Step|Step 7]]