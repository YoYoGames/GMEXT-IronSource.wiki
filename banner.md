<a id="top"></a>

# **Banner**

This module contains all functions that handle managing banner ads.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [ironsource_banner_init](banner#ironsource_banner_init)
* [ironsource_banner_create](banner#ironsource_banner_create)
* [ironsource_banner_move](banner#ironsource_banner_move)
* [ironsource_banner_show](banner#ironsource_banner_show)
* [ironsource_banner_hide](banner#ironsource_banner_hide)
* [ironsource_banner_remove](banner#ironsource_banner_remove)
* [ironsource_banner_get_width](banner#ironsource_banner_get_width)
* [ironsource_banner_get_height](banner#ironsource_banner_get_height)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [BannerSize](banner#bannersize)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_banner_init

This function initialises the ironSource SDK for the Banner ad unit.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> ironsource_banner_init()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_banner_init"`|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_banner_create

Creates and displays a banner ad with the specified placement, size and position.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> ironsource_banner_create(placement_name, size, bottom)
> ```

|Argument|Type|Description|
|----|----|----|
|placement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the ad placement.|
|size|[BannerSize](banner#bannersize)|The size of the banner ad.|
|bottom|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The position of the banner ad (`false`: top, `true`: bottom).|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

If the banner loaded successfully:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_banner_loaded"`|

<br>

If the banner was clicked:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_banner_clicked"`|

<br>

If the banner was presented:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_banner_presented"`|

<br>

If the banner was dismissed:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_banner_dismissed"`|

<br>

If the application was left due to banner interaction:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_banner_left_application"`|

<br>

If the banner failed to load:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_banner_load_failed"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message.|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_banner_move

Moves the banner ad to the top or bottom of the screen based on the input value.

<br>

**Syntax:**

> ```gml
> ironsource_banner_move(bottom)
> ```

|Argument|Type|Description|
|----|----|----|
|bottom|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The position of the banner ad (`false`: top, `true`: bottom).|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_banner_show

Makes the banner ad visible if it exists.

<br>

**Syntax:**

> ```gml
> ironsource_banner_show()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_banner_hide

Hides the banner ad if it exists.

<br>

**Syntax:**

> ```gml
> ironsource_banner_hide()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_banner_remove

Removes and destroys the banner ad and its layout if they exist.

<br>

**Syntax:**

> ```gml
> ironsource_banner_remove()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_banner_get_width

Returns the width of the banner ad.

<br>

**Syntax:**

> ```gml
> ironsource_banner_get_width()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_banner_get_height

Returns the height of the banner ad.

<br>

**Syntax:**

> ```gml
> ironsource_banner_get_height()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# BannerSize

These constants represent the size of a given banner.

These constants are referenced by the following functions:

* [ironsource_banner_create](banner#ironsource_banner_create)

<br>

|Member|Description|
|----|----|
|`Ironsource_BannerSize_Banner`|Represents the size of a normal banner.|
|`Ironsource_BannerSize_Large`|Represents a banner of a large size.|
|`Ironsource_BannerSize_Rectangle`|Represents a rectangular banner.|
|`Ironsource_BannerSize_Smart`|Represents a dynamically sized banner that adapts to the mobile screen.|

<br>