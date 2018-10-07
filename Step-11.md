### [[Previous Step|Step 10]]

# Copy Assets

## Update gd-sprest library

In order to use the gd-sprest library in an SPFx project, we must set the page context. Reference the [SPFx](https://gunjandatta.github.io/development/spfx) guidance for additional details.

### src/webparts/listWebPart/ListWebPartWebPart.ts

#### Import the Context Information

```
import { ContextInfo } from "gd-sprest";
```

#### Set the Page Context

```
public render(): void {
  // Set the page context
  ContextInfo.setPageContext(this.context.pageContext);
  …
}
```

## 

The ```wp.ts``` source file is all we really need to copy. For real-world solutions, I recommend you create components that are separated from the webpart. The webpart can just act as a shell for what you are trying to display. This will make upgrading the solution much easier.

