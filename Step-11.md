### [[Previous Step|Step 10]]

# Copy Assets

## src/webparts/listWebPart/ListWebPartWebPart.ts

### Import the Context Information

```
import { ContextInfo, List, SPTypes, Types } from "gd-sprest";
import { Components } from "gd-sprest-bs";
```

#### Copy the Code

Copy the renderTable method from the ```wp.ts``` source file.

#### Set the Page Context

In order to use the gd-sprest library in an SPFx project, we must set the page context. Reference the [SPFx](https://gunjandatta.github.io/development/spfx) guidance for additional details. Clear the default render() method and replace it with the code to initialize the gd-sprest library.

```
public render(): void {
  // Set the page context
  ContextInfo.setPageContext(this.context.pageContext);
}
```

#### Load Method

Display a loading message, and query the demo list for the items. After loading it, we will call the renderTable method we copied earlier.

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