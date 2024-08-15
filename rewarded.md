<a id="top"></a>

# **Rewarded Video**

This module contains all functions that handle managing rewarded video ads.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [ironsource_rewarded_video_init](rewarded#ironsource_rewarded_video_init)
* [ironsource_rewarded_video_load](rewarded#ironsource_rewarded_video_load)
* [ironsource_rewarded_video_show](rewarded#ironsource_rewarded_video_show)
* [ironsource_rewarded_video_is_ready](rewarded#ironsource_rewarded_video_is_ready)
* [ironsource_rewarded_video_is_capped](rewarded#ironsource_rewarded_video_is_capped)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_rewarded_video_init

This function initialises the ironSource SDK for the Rewarded Video ad unit.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> ironsource_rewarded_video_init()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

If the rewarded video is ready to be shown:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_ready"`|

<br>

If the banner loaded successfully:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_load_failed"`.|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message.|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_rewarded_video_load

Loads an rewarded video ad.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> ironsource_rewarded_video_load()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

If the rewarded video ad loaded successfully:

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_ready"`|

<br>

If the rewarded video ad failed to load

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_load_failed"`|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message.|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_rewarded_video_show

Shows the rewarded video ad for the specified placement if it is available.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> ironsource_rewarded_video_show(placement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|placement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the ad placement.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

Triggered when the Rewarded Video ad view has opened. Your game will lose focus.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_opened"`.|

<br>

Triggered when the Rewarded Video ad view is about to be closed. Your game will regain its focus.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_closed"`.|

<br>

Triggered when the user finished watching the video and should be rewarded.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_rewarded"`.|
|reward_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the reward.|
|reward_amount|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The amount the player should be rewarded.|

<br>

Triggered when the rewarded video ad failed to show.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_show_failed"`.|

<br>

Triggered when the video ad was clicked. This callback is not supported by all networks, and we recommend using it only if it's supported by all networks you included in your build.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_clicked"`.|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_rewarded_video_is_ready

Checks if the rewarded video ad is available to be shown.

<br>

**Syntax:**

> ```gml
> ironsource_rewarded_video_is_ready()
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

# ironsource_rewarded_video_is_capped

Checks if the rewarded video ad for the specified placement is capped.

<br>

**Syntax:**

> ```gml
> ironsource_rewarded_video_is_capped(placement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|placement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|- The name of the ad placement.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>