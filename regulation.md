<a id="top"></a>

# **Regulation**

This module contains all functions related to regulation and user consent.

See: [Regulation Advanced Settings](https://developers.is.com/ironsource-mobile/android/regulation-advanced-settings/)

## Functions

These are the functions of this module:

* [ironsource_set_consent](regulation#ironsource_set_consent)
* [ironsource_set_metadata](regulation#ironsource_set_metadata)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_set_consent

This function updates a user's consent status.

See: [Regulation Advanced Settings](https://developers.is.com/ironsource-mobile/android/regulation-advanced-settings/)

> Important
>
>  You should make sure to request the user's consent before setting this value to `true`. If a consent is not obtained, you should not initialise the ironSource SDK. See **Consent Support** and **Privacy Directive** under [ironSource SDK implementations under the GDPR](https://developers.is.com/ironsource-mobile/general/making-sure-youre-compliant-post-gdpr).

> Important
>
>  This function must be called before initialising the extension using [ironsource_init](general#ironsource_init).

<br>

**Syntax:**

> ```gml
> ironsource_set_consent(enable)
> ```

|Argument|Type|Description|
|----|----|----|
|enable|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the user provided consent.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ironsource_set_metadata

This function sets metadata related to privacy compliance.

See: [Regulation Advanced Settings](https://developers.is.com/ironsource-mobile/android/regulation-advanced-settings/)

> Important
>
>  The metadata must be set before initialising the extension using [ironsource_init](general#ironsource_init). See [Regulation Advanced Settings](developers.is.com/ironsource-mobile/android/regulation-advanced-settings) > **US Privacy Compliance**.

<br>

**Syntax:**

> ```gml
> ironsource_set_metadata(key, value)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The key to set|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value to assign to the key|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>