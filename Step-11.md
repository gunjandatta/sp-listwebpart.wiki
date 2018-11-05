### [[Previous Step|Step 10]]

# Copy Assets

## src/webparts/listWebPart/ListWebPartWebPart.ts

### Imports

We will import the references from the gd-sprest and gd-sprest-bs libraries.

```
import { ContextInfo, List, SPTypes, Types } from "gd-sprest";
import { Components } from "gd-sprest-bs";
```

* ContextInfo - Required to set the page context for SPFx projects
* List - Used to query the ```Demo List``` for data
* SPTypes - Used to reference the ```ControlMode``` enumerator for the list item form type
* Types - Interface reference
* Components - The bootstrap components

#### Copy the Code

Copy the renderTable method from the ```wp.ts``` source file.

```
// Method to render the table
protected renderTable(el: HTMLElement, listName: string, items: Array<Types.SP.IListItemQueryResult>) {
    // Render the table
    Components.Table({
      el,
      rows: items,
      columns: [
        {
          name: "Actions",
          isHidden: true,
          onRenderCell: (el, col, item: Types.SP.IListItemQueryResult) => {
            // Render an edit button
            Components.Button({
              el,
              isSmall: true,
              text: "Edit",
              type: Components.ButtonTypes.Secondary,
              onClick: (btn) => {
                // Get the form element
                let elForm = document.querySelector("#dlg-listform");
                if (elForm == null) {
                  // Create the element
                  elForm = document.createElement("div");
                  elForm.id = "dlg-listform";
                  document.body.appendChild(elForm);
                }

                // Render a list form
                Components.ListFormDialog({
                  el: elForm,
                  controlMode: SPTypes.ControlMode.Edit,
                  itemId: item.Id,
                  listName: listName,
                  visible: true,
                  modalProps: {
                    onClose: () => {
                      // Remove the form element
                      document.body.removeChild(elForm);
                    }
                  }
                });
              }
            });
          }
        },
        {
          name: "Title"
        },
        {
          name: "Description"
        }
      ]
    });
}
```

#### Set the Page Context

In order to use the gd-sprest library in an SPFx project, we must set the page context. Reference the [SPFx](https://gunjandatta.github.io/development/spfx) guidance for additional details. Clear the default render() method and replace it with the code to initialize the gd-sprest library.

```
public render(): void {
  // Set the page context
  ContextInfo.setPageContext(this.context.pageContext);
}
```

#### Load Method

Display a loading message, and query the demo list for the items. After loading it, we will call the renderTable method we copied earlier. Add this code in the ```render``` method.

```
// Render a loading dialog
let progress = Components.Progress({
  el: this.domElement,
  isAnimated: true,
  isStriped: true,
  size: 100,
  label: "Loading the List Data"
});

// Get the demo list
List("Demo List")
  // Get the items
  .Items()
  // Set th equery
  .query({
    OrderBy: ["Title"]
  })
  // Execute the request
  .execute(items => {
    // Remove the progress bar
    this.domElement.removeChild(progress.el);

    // Render the table
    this.renderTable(this.domElement, "Demo List", items.results);
  });
```

### [[Next Step|Step 12]]