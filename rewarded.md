<a id="top"></a>

# **Rewarded Video**

This is module contains all functions that handle managing rewarded video ads.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [ironsource_rewarded_video_init](rewarded#ironsource_rewarded_video_init)
* [ironsource_rewarded_video_show](rewarded#ironsource_rewarded_video_show)
* [ironsource_rewarded_video_is_ready](rewarded#ironsource_rewarded_video_is_ready)
* [ironsource_rewarded_video_is_capped](rewarded#ironsource_rewarded_video_is_capped)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_rewarded_video_init

This function initializes the IronSource SDK for the Rewarded Video ad unit.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```
> ironsource_rewarded_video_init()
> ```

<br>

**Returns:**

> [undefined](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

Triggered when the rewarded video initialization process starts:

|Key|Type|Description|
|----|----|----|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_init"`|

<br>

If the rewarded video is ready to be shown:

|Key|Type|Description|
|----|----|----|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_ready"`|

<br>

If the rewarded video availability changes:

|Key|Type|Description|
|----|----|----|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_availability_changed"`|
|available|[boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the rewarded video available or not.|

<br>

If the banner loaded successfuly:

|Key|Type|Description|
|----|----|----|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_load_failed"`.|
|error|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message.|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_rewarded_video_show

Shows the rewarded video ad for the specified placement if it is available.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```
> ironsource_rewarded_video_show(placement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|placement_name|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the ad placement.|

<br>

**Returns:**

> [undefined](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

Triggered when the Rewarded Video ad view has opened. Your game will loose focus

|Key|Type|Description|
|----|----|----|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_opened"`.|

<br>

Triggered when the Rewarded Video ad view is about to be closed. Your game will regain its focus.

|Key|Type|Description|
|----|----|----|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_closed"`.|

<br>

Triggered when the video ad starts playing

|Key|Type|Description|
|----|----|----|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_started"`.|

<br>

Triggered when the video ad ends playing

|Key|Type|Description|
|----|----|----|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_ended"`.|

<br>

Triggered when the user completed to watch the video, and should be rewarded.

|Key|Type|Description|
|----|----|----|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_rewarded"`.|
|reward_name|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the reward.|
|reward_amount|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The amount the player should be rewarded.|

<br>

Triggered when the rewarded video ad was failed to show

|Key|Type|Description|
|----|----|----|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_show_failed"`.|

<br>

Triggered when the video ad was clicked. This callback is not supported by all networks, and we recommend using it only if it's supported by all networks you included in your build

|Key|Type|Description|
|----|----|----|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ironsource_rewarded_video_clicked"`.|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_rewarded_video_is_ready

Checks if the rewarded video ad is available to be shown.

<br>

**Syntax:**

> ```
> ironsource_rewarded_video_is_ready()
> ```

<br>

**Returns:**

> [real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_rewarded_video_is_capped

Checks if the rewarded video ad for the specified placement is capped.

<br>

**Syntax:**

> ```
> ironsource_rewarded_video_is_capped(placement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|placement_name|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|- The name of the ad placement.|

<br>

**Returns:**

> [real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>