### [[Previous Step|Step 3]]

# [wp.ts](https://raw.githubusercontent.com/gunjandatta/sp-listwebpart/master/src/wp.ts)

The [gd-sprest-bs](https://gunjandatta.github.io/extras/bs) library extends the [Bootstrap](https://getbootstrap.com) framework and includes the components designed for SharePoint.

## Import the Bootstrap Components & WebParts

```
import { SPTypes, Types } from "gd-sprest";
import { Components, WebParts } from "gd-sprest-bs";
```

## Create the WebPart

We will create an instance of the list webpart. The onRenderItems event will give us the selected list information, as well as the items. We will render a table, with a button to edit the item. The element and configuration id properties will be used in [[Step 5]], where we define the webpart.

```
/**
 * WebPart
 */
export const WebPart = () => {
    // Create the list webpart
    WebParts.WPList({
        elementId: "wp-demolist",
        cfgElementId: "wp-demolistcfg",
        onRenderItems: (wpInfo, items) => {
            // Render the table
            renderTable(wpInfo.el, wpInfo.cfg.ListName, items as any);
        }
    });
}
```

### Render Table Method

We will create a renderTable method to contain the logic for rendering the data to an html element. This will make upgrading the solution to SPFx much simpler.

```
    // Method to render the table
    let renderTable = (el: HTMLElement, listName: string, items: Array<Types.SP.IListItemQueryResult>) => {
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

### [[Next Step|Step 5]]