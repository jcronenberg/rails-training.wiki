# ScrollTextLabel
## Description
A **Label** that scrolls text right to left if it clips parent size.

This only works if the parent clips the text as it scrolls via changing it's position.  
WARNING! It doesn't work if the text clips via [member Label.clip_text] and [member Label.clip_text] needs to be set to false.  
Use [ScrollTextLabel.set_new_text()](../ScrollTextLabel#set_new_text) to modify the text. Modifying the text directly will break position and size.
