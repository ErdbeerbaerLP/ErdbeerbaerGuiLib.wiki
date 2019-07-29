An GUI can have multiple pages. To do that, you first need to set the amount of pages in the buildGui() method. To do that just call `this.setAmountOfPages(amount);`

Then assign your components to the pages. By default they are on page `-1` which is global. To change that you can either call `component.assignToPage(page);` or `this.assignComponentToPage(component, page);`

To change the page of the GUI just call `setPage(page);`, `nextPage();` or `prevPage();`.

The GUI will only display the components from the current page and from page `-1`