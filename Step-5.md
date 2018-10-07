### [[Previous Step|Step 4]]

# [cfg.ts](https://raw.githubusercontent.com/gunjandatta/sp-ribbonbtn/master/src/cfg.ts)

The [gd-sprest](https://gunjandatta.github.io/topics/automation) library has Helper components to make SharePoint development easier.

## Import the Components

```
import { Helper } from "gd-sprest";
```

## Create the Configuration

Utilize the intellisense to help build the configuration. We will include the configuration for our test list, as well as a method for generating the test data.

```
import { Helper, List, SPTypes } from "gd-sprest";

/**
 * Configuration
 */
export const Configuration = {
    List: Helper.SPConfig({
        ListCfg: [
            {
                ListInformation: {
                    BaseTemplate: SPTypes.ListTemplateType.GenericList,
                    Title: "Demo List",
                    Description: "Datasource for the sp-listwepbart demo project."
                },
                CustomFields: [
                    {
                        name: "Description",
                        title: "Description",
                        type: Helper.SPCfgFieldType.Note
                    }
                ],
                ViewInformation: [
                    {
                        ViewName: "All Items",
                        ViewFields: [
                            "LinkTitle", "Description"
                        ],
                        ViewQuery: '<OrderBy><FieldRef Name="Title" /></OrderBy>'
                    }
                ]
            }
        ]
    }),

    generateTestData: () => {
        // Log
        console.log("Generating the test data...");

        // Get the demo list
        let list = List("Demo List");

        // Create a loop
        for (let i = 1; i <= 25; i++) {
            // Create an item
            list.Items().add({
                Title: "Test " + i,
                Description: "This is the description for test " + i + "."
            }).execute(true); // Set true to wait for the previous request to be completed
            // Note - If you are developing Online, use the "batch" method instead of "execute"
        }

        // Wait for the requests to complete
        list.done(() => {
            // Log
            console.log("Test data completed successfully.");
        });
    }
};
```

### [[Next Step|Step 6]]