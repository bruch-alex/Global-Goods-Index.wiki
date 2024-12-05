The ```ThemeSwitcherController``` class is part of the ```controllers``` package
```(package org.example.globalgoodsindex.controllers).```
It is responsible for handling theme switching in the UI. The controller interacts with the ```ThemeManager``` to apply
the
selected theme and store the user's theme preferences. It provides a menu for selecting between different themes (light,
dark, nord)
using [RadioMenuItems](https://openjfx.io/javadoc/15/javafx.controls/javafx/scene/control/RadioMenuItem.html).

## FXML

<img alt="themeSwitcherController" src="https://github.com/user-attachments/assets/7c50adb4-c996-4de6-819f-3f2cc899973b">


## Methods

### ```initialize```

#### Purpose:

Initializes the theme switcher by setting up the UI components, applying the saved theme, and handling user selection.

#### Description:

- Binds the theme menu to
  a [ToggleGroup](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/ToggleGroup.html) and sets up the
  [RadioMenuItem](https://openjfx.io/javadoc/15/javafx.controls/javafx/scene/control/RadioMenuItem.html) options for
  different themes.
- [Adds a listener to the ToggleGroup](https://www.javatips.net/api/javafx.scene.control.togglegroup) to change the
  theme when the user selects a different option.

___

### ```initializeToggleGroup```

#### Purpose:

Sets the ToggleGroup for the theme menu items.

#### Description:

- Associates each ```RadioMenuItem``` with the same ```ToggleGroup``` to ensure that only one option can be selected at
  a time.

___

### ```selectMenuItemForTheme```

#### Purpose:

Selects the appropriate menu item based on the saved theme.

#### Description:

- Checks the saved theme and selects the corresponding ```RadioMenuItem``` (e.g., ```lightThemeMenuItem``` for "
  PrimerLight").

___

### ```bindStrings```

#### Purpose:

Binds the text property of the theme switcher menu to a language resource.

#### Description:

- Uses ```L10N.createStringBinding()``` to bind the text of the theme switcher to a language string, enabling
  internationalization.

