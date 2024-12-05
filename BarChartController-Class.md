The ```BarChartController``` class is part of the ```controllers``` package
```(package org.example.globalgoodsindex.controllers) ```.

It manages a **BarChart** that dynamically displays data based on selected products and salaries. It allows users to see
how many products can be purchased with the average net salary in different countries. The class listens for changes in
product and
salary selection, updates the chart, and refreshes the UI when the language changes.

## FXML

<img alt="barChartController" src="https://github.com/user-attachments/assets/1315f1fb-21c4-4021-ba4a-167b36b2b4d0">


## Methods

### ```initialize```

#### Purpose:

Initializes the BarChart by setting up listeners for products, salaries, and language changes.

#### Description:

- Binds axis labels to localized strings.
- Sets up listeners to track changes in product and salary selections.
- Sets up a listener for language changes to refresh the UI when necessary.

___

### ```bindStrings```

#### Purpose:

Binds the x and y-axis labels to localized strings.

#### Description:

- Uses ```L10N.createStringBinding()``` to bind the axis labels to the appropriate strings for "country" and "amount".

___

### ```setupProductListeners```

#### Purpose:

Sets up listeners to track product selection changes.

#### Description:

- Adds a listener to each product’s selection property. If a product is selected, it triggers the
  ```addProductToChart()```
  method to add the product to the chart. If deselected, it calls the ```removeProductFromChart()``` method to remove
  the
  product from the chart.

___

### ```setupSalariesListeners```

#### Purpose:

Sets up listeners to track country selection changes.

#### Description:

- Adds a listener to each salary’s selection property. If a salary (country) is selected, it triggers the
  ```addSalariesToChart()``` method to add the salary data to the chart. If deselected, it calls the
  ```removeSalariesFromChart()```
  method to remove the salary data.

___

### ```setupLanguageChangeListener```

#### Purpose:

Sets up a listener to refresh the UI when the language changes.

#### Description:

- Listens for changes to the y-axis label and calls the ```refreshUI()``` method to update the chart with the new
  language.

___

### ```refreshUI```

#### Purpose:

Refreshes the entire BarChart UI.

#### Description:

- Clears the chart and re-adds all selected products and salaries.
- This method is called when the language changes to update the UI.

___

### ```addDataPoint```

#### Purpose:

Adds a data point to the chart for a product and salary, calculating how many units of the product can be purchased with
the salary.

#### Description:

- Retrieves the product price for the given salary's country. If the price is invalid (less than 0), it shows a
  notification to the user(toast
  message) and exits.
- Calculates the number of products that can be purchased using the salary and price.
- Creates a data point ```(XYChart.Data<String, Number>)``` with:
    - ```XValue```: The country name (salary).
    - ```YValue```: The number of products purchasable.
- Adds the data point to the chart and attaches a tooltip showing detailed information (salary, product price, and
  products count).

___

### ```createTooltip```

#### Purpose:

Creates a [Tooltip](https://www.geeksforgeeks.org/javafx-tooltip/) displaying salary, product price, and purchasable
quantity.

#### Description:

- Constructs a tooltip with formatted information about salary, product price, and how many products can be purchased
  with the salary.

#### Example Usage:

```java
new Tooltip(countryName, productName, salary, price, productsCount);
```