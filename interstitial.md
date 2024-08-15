<a id="top"></a>

# **Interstitial**

This module contains all functions that handle managing interstitial ads.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [ironsource_interstitial_init](interstitial#ironsource_interstitial_init)
* [ironsource_interstitial_load](interstitial#ironsource_interstitial_load)
* [ironsource_interstitial_is_capped](interstitial#ironsource_interstitial_is_capped)
* [ironsource_interstitial_show](interstitial#ironsource_interstitial_show)
* [ironsource_interstitial_is_ready](interstitial#ironsource_interstitial_is_ready)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_interstitial_init

This function initialises the ironSource SDK for the Interstitial ad unit.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> ironsource_interstitial_init()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_interstitial_init"`|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_interstitial_load

Loads an interstitial ad.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> ironsource_interstitial_load()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

If the interstitial loaded successfully:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_interstitial_ready"`|

<br>

If the interstitial failed to load

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_interstitial_load_failed"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message.|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_interstitial_is_capped

Checks if the interstitial ad for the specified placement is capped.

<br>

**Syntax:**

> ```gml
> ironsource_interstitial_is_capped(placement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|placement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the ad placement.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_interstitial_show

Shows the interstitial ad for the specified placement if it is ready.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> ironsource_interstitial_show(placement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|placement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the ad placement.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

If the interstitial showed successfully:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_interstitial_show_succeeded"`|

<br>

If the interstitial failed to show:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_interstitial_show_failed"`|

<br>

If the interstitial was clicked:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_interstitial_clicked"`|

<br>

If the interstitial was opened:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_interstitial_opened"`|

<br>

If the interstitial was closed:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_interstitial_closed"`|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_interstitial_is_ready

Checks if the interstitial ad is ready to be shown.

<br>

**Syntax:**

> ```gml
> ironsource_interstitial_is_ready()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>