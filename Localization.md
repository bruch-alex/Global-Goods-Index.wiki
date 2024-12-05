# Localization process

`Entry` class has `StringProperty name` for displayed name. We create Binding in a Constructor with help of L10N class; 

# L10N class

## Description

The L10N class provides utility methods for handling localization (L10N) in a JavaFX application.

## Key Methods

**get(String key)** : Returns translation for provided `key`

**createStringBinding** : Creates a StringBinding that fetches a localized string based on the key and locale.

**createShortNameBinding** : Retrieves a short name binding for a Product object based on its database name.