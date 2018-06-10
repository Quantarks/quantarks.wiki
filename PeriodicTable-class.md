# `PeriodicTable` class

This class is the main class that accesses the `elements.json` file, and is responsible for most of the offline capabilities of the Quantarks&trade; app.

## Public Methods

1. <code>getAllElements()</code>
    - Gets everything in the `elements.json` file
    - **Returns** a [`JSONArray`](https://developer.android.com/reference/org/json/JSONArray) object that contains all information about the elements that are available offline.<br><br>
1. `getElementByNumber(int atomicNumber)`
    - Finds a chemical element by its atomic number
    - **Returns** a [`JSONObject`](https://developer.android.com/reference/org/json/JSONObject) that contains all information about the element found; **`null`** if not found.<br><br>
1. `getElementBySymbol(String symbol)`
    - Finds a chemical element by its symbol
    - **Returns** a [`JSONObject`](https://developer.android.com/reference/org/json/JSONObject) that contains all information about the element found; **`null`** if not found.<br><br>
1. `getElementByName(String name)`
    - Finds a chemical element by its name
    - **Returns** a [`JSONObject`](https://developer.android.com/reference/org/json/JSONObject) that contains all information about the element found; **`null`** if not found.<br><br>
1. `getDiscoverers(int atomicNumber)`,<br>`getDiscoverers(String symbol)`,<br>`getDiscoverers(String name)`
    - Finds a chemical element by its atomic number, symbol, or name, and returns its discoverer/discoverers
    - **Returns** a [`List<String>`](https://developer.android.com/reference/java/util/List) that represents all of the element's discoverers; **`null`** if the element has not been found.<br><br>
1. `getDiscoveryDate(int atomicNumber)`,<br>`getDiscoveryDate(String symbol)`,<br>`getDiscoveryDate(String name)`
    - Finds a chemical element by its atomic number, symbol, or name, and returns its discovery date
    - **Returns** a [`String`](https://developer.android.com/reference/java/lang/String) that represents the date of discovery of this element; **`null`** if the element has not been found.
    - **Comments:** This cannot be a [`Date`](https://developer.android.com/reference/java/util/Date) object because the `elements.json` file contains things like `"unknown"`, year of discovery, year ranges, and others that cannot be converted into a [`Date`](https://developer.android.com/reference/java/util/Date) object.<br><br>
1. `getAppearance(int atomicNumber)`,<br>`getAppearance(String symbol)`,<br>`getAppearance(String name)`
    - Finds a chemical element by its atomic number, symbol, or name, and returns its appearance.
    - **Returns** a [`String`](https://developer.android.com/reference/java/lang/String) that represents the appearance of this element. **`null`** if the element has not been found.<br><br>
1. `getUses(int atomicNumber)`,<br>`getUses(String symbol)`,<br>`getUses(String name)`
    - Finds a chemical element by its atomic number, symbol, or name, and returns its uses.
    - **Returns** a [`List<String>`](https://developer.android.com/reference/java/util/List) that represents all of the element's uses; **`null`** if the element has not been found.<br><br>
1. `getDangers(int atomicNumber)`,<br>`getDangers(String symbol)`,<br>`getDangers(String name)`
    - Finds a chemical element by its atomic number, symbol, or name, and returns its dangers.
    - **Returns** a [`List<String>`](https://developer.android.com/reference/java/util/List) that represents all of the element's dangers; **`null`** if the element has not been found.<br><br>
1. `getPlaces(int atomicNumber)`,<br>`getPlaces(String symbol)`,<br>`getPlaces(String name)`
    - Finds a chemical element by its atomic number, symbol, or name, and returns its places of abundance.
    - **Returns** a [`List<String>`](https://developer.android.com/reference/java/util/List) that represents all of the element's places of abundance; **`null`** if the element has not been found.<br><br>
1. `getNameOrigin(int atomicNumber)`,<br>`getNameOrigin(String symbol)`,<br>`getNameOrigin(String name)`
    - Finds a chemical element by its atomic number, symbol, or name, and returns its name's origin.
    - **Returns** a [`String`](https://developer.android.com/reference/java/lang/String) that represents the origin of the element's name. **`null`** if the element has not been found.<br><br>
1. `getHistory(int atomicNumber)`,<br>`getHistory(String symbol)`,<br>`getHistory(String name)`
    - Finds a chemical element by its atomic number, symbol, or name, and returns its history.
    - **Returns** a [`String`](https://developer.android.com/reference/java/lang/String) that represents the element's history. **`null`** if the element has not been found.<br><br>
