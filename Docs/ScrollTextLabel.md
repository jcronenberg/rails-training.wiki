# ScrollTextLabel
Inherits: **Label**  
## Description
A **Label** that scrolls text right to left if it clips parent size.

This only works if the parent clips the text as it scrolls via changing it's position.  
WARNING! It doesn't work if the text clips via [member Label.clip_text] and [member Label.clip_text] needs to be set to false.  
Use [ScrollTextLabel.set_new_text()](ScrollTextLabel#set_new_text) to modify the text. Modifying the text directly will break position and size.

## Properties
* **String** __original_text_
* **Variant** __tween_
* **float** [cooldown](#-float-cooldown)  default: 0.0
* **float** [scroll_speed](#-float-scroll_speed)  default: 5.0
* **String** [separator_string](#-String-separator_string)  default: ""

## Methods
* **void** [set_new_text](#-void-set_new_text)(value: String)
## Property Descriptions
### • **float** cooldown
default: 0.0

When a full scroll happened a cooldown can be set before another scroll happens
### • **float** scroll_speed
default: 5.0

Scroll speed of the text. This is dependent on the length of the text. It gets passed to the tween with the calculation: **code**text_length / scroll_speed[/code].
### • **String** separator_string
default: ""

When text is scrolled what string should be appended to separate it.

