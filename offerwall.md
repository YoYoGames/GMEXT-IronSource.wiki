<a id="top"></a>

# **Offerwall**

This module contains all functions that handle managing offerwall ads.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [~~ironsource_offerwall_init~~ :no_entry:](offerwall#ironsource_offerwall_init)
* [~~ironsource_offerwall_get_credits~~ :no_entry:](offerwall#ironsource_offerwall_get_credits)
* [~~ironsource_offerwall_show~~ :no_entry:](offerwall#ironsource_offerwall_show)
* [~~ironsource_offerwall_set_client_side_callbacks~~ :no_entry:](offerwall#ironsource_offerwall_set_client_side_callbacks)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_offerwall_init

> :no_entry: This function was **deprecated** with version 1.0.2.

This function initialises the ironSource SDK for the Offerwall ad unit.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> ironsource_offerwall_init()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

Triggered when Offerwall initialization starts.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_offerwall_init"`|

<br>

Triggered when there is a change in the Offerwall availability status.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_offerwall_availability_changed"`|
|available|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value will change to `true` when Offerwall is available.<br>You can then show the offerwall by calling [~~ironsource_offerwall_show~~ :no_entry:](offerwall#ironsource_offerwall_show).|

<br>

**Versioning:**

* `1.0.2` - :no_entry: This function was **deprecated**.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_offerwall_get_credits

> :no_entry: This function was **deprecated** with version 1.0.2.

Call this function to check if the Steam API was correctly initialised.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> ironsource_offerwall_get_credits()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

Triggered when the function call succeeds

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_offerwall_credited"`|
|credits|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of credits the user has earned.|
|total_credits|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total number of credits ever earned by the user.|
|total_credits_flag|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|In some cases, ironSource won’t be able to provide the exact number of credits since the last event. In this case the `credits` will be equal to the `total_credits`, and this flag will be `true`.|

<br>

Triggered when the method [~~ironsource_offerwall_get_credits~~ :no_entry:](offerwall#ironsource_offerwall_get_credits) fails to retrieve the user's credit balance info.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_offerwall_credits_failed"`|

<br>

**Versioning:**

* `1.0.2` - :no_entry: This function was **deprecated**.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_offerwall_show

> :no_entry: This function was **deprecated** with version 1.0.2.

Shows the Offerwall to the user if it's currently available.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> ironsource_offerwall_show()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

Triggered when the Offerwall successfully loads for the user.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_offerwall_opened"`|

<br>

Triggered when the method [~~ironsource_offerwall_show~~ :no_entry:](offerwall#ironsource_offerwall_show) is called and the OfferWall fails to load.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_offerwall_show_failed"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message.|

<br>

Triggered when the user is about to return to the application after closing the Offerwall.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_offerwall_closed"`|

<br>

**Versioning:**

* `1.0.2` - :no_entry: This function was **deprecated**.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_offerwall_set_client_side_callbacks

> :no_entry: This function was **deprecated** with version 1.0.2.

Call this function to check if the Steam API was correctly initialised.

<br>

**Syntax:**

> ```gml
> ironsource_offerwall_set_client_side_callbacks()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Versioning:**

* `1.0.2` - :no_entry: This function was **deprecated**.

<br>

<br>