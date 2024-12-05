The `CountryListController` class is part of the `controllers` package (`package org.example.globalgoodsindex.controllers`). It serves as the controller for the country list view in the JavaFX application, managing the display of countries (or salaries) and handling user interactions such as searching and filtering the list. The class uses localization to bind UI components like labels and placeholders to localized strings.

## Methods

### `initialize`

#### Purpose:

Initializes the controller and binds UI elements, sets up the country list, and implements the search functionality.

#### Description:

- This method is called automatically when the FXML file is loaded.
- It binds UI components (label text and search field prompt text) to localized strings using `L10N.createStringBinding`.
- The method sets the country list (`countryList`) to display salary data retrieved from the application’s data handler (`App.dataHandler.getSalaries()`).
- A custom cell factory (`CheckBoxFactory`) is used for rendering items in the list.
- It also listens to text changes in the `countrySearchField` and filters the country list based on the search query, displaying only the countries whose names contain the search text (case-insensitive).

#### Error Handling:

- None.

___

### `bindStrings`

#### Purpose:

Binds localized strings to UI components.

#### Description:

- This method binds the text of the `labelCountries` label and the prompt text of the `countrySearchField` text field to localized strings using `L10N.createStringBinding`.
- The strings are dynamically updated whenever the locale changes.

#### Error Handling:

- None.

# CheckBoxFactory

The `CheckBoxFactory` class is part of the `controllers` package (`package org.example.globalgoodsindex.controllers`). It extends `ListCell<Entry>` and serves as a custom cell factory for displaying `Entry` objects in a `ListView`. The class uses a `CheckBox` for each list item and binds the relevant properties to create an interactive user interface for selecting entries, such as products or other entries.

## Methods

### `updateItem`

#### Purpose:

Updates the cell's content with a `CheckBox` and binds the appropriate properties to display the entry's data.

#### Description:

- This method is called automatically by the `ListView` to update each item in the list.
- It first checks if the item (`entry`) is empty or null. If so, it removes the graphic from the cell.
- For non-empty entries, it creates a new `CheckBox` and binds the checkbox's text to the entry's name.
  - If the `entry` is an instance of `Product`, it binds the `CheckBox`'s text to the short name of the product using `L10N.createShortNameBinding`.
  - Otherwise, it binds the checkbox's text to the name property of the `Entry` using `entry.nameProperty()`.
- The `selectedProperty()` of the `CheckBox` is bound bidirectionally to the `selectedProperty()` of the `entry`, allowing the checkbox to reflect changes in the selection state and vice versa.
- Finally, it sets the `CheckBox` as the graphic for the cell, displaying it in the `ListView`.

#### Error Handling:

- None.