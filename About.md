# Overview

![localhost_3000_](https://user-images.githubusercontent.com/15196815/166434783-e8db1f51-e415-4e57-905a-f7f3a4e360c6.png)
![localhost_3000_ (3)](https://user-images.githubusercontent.com/15196815/166452020-20ed35d6-42f2-40ab-b86b-b3684e43575f.png)

This applications is showing you countdown until nearest weekends. \
It consists of main sections:
* Header
* App title
* Timer

## Header
Inside header there are:
* Settings button - opens **Settings modal** dialog
* Theme switcher - switched theme

## App title
It consists of only single text "Weekends countdown".


## Timer
Shows countdown until nearest weekends. \
When Timer finishes, it disappears and instead shows **Greetings text**

# Main flow
On applications start, timer starts countdown. \
When countdown finishes (all numbers are 0 (zero)), timer hides, \
and instead shows Greetings text.

# Timer
It consists of:
* Timer header - text located above timer
* Countdown

## Timer text
This text never changes and hides along with timer.

## Countdown
It consists of 4 Digital blocks. \
Each **Digit block** has title, digit, separator.

## Behaviour
When application stats, timer starts countdown to predefined day and hour. \
When countdown finishes (reaches zero), it hides along with its **Time text**. \
Instead of it **Greeting text** appears.

![localhost_3000_ (1)](https://user-images.githubusercontent.com/15196815/166450061-17d7e4d5-7e75-4094-bca2-386f748c5822.png)
![localhost_3000_ (4)](https://user-images.githubusercontent.com/15196815/166452193-43f72c4b-91a5-4cfa-b529-c78fc028eec1.png)

# Settings modal
![localhost_3000_ (2)](https://user-images.githubusercontent.com/15196815/166451247-32f3a5b5-be61-467f-a29f-705502657a61.png)
![localhost_3000_ (5)](https://user-images.githubusercontent.com/15196815/166452349-8b48f43c-c336-4a16-b01f-f95414dd2b8a.png)

By clicking on settings icon, **Settings modal** shows. \
By clicking outside of modal, settings closes.

It consists of:
* Title - "Settings" (this text never changes)
* Body - list of parameters with labels
* Action buttons - Apply, Cancel

## Body
Settings stored in browser local storage. \
On first load, default values are applied. \
On next **Timer** count, settings applies to it.

* **Greetings text** shows after **Timer** finishes. \
Max length is 20 any symbols.

* **Day** sets a number of day in range [1, 6], where 1 is Monday and 6 is Saturday

* **Hour** sets a number of hour in range [0, 23]

* **Use system theme** sets behaviour whether to use system theme by default. \
On enabled, main **Theme switcher** hides, because now is used system theme.

## Action buttons
* **Apply** button saves settings to browser local storage, and closes modal.
* **Cancel** button closes modal.

# Theme switcher
Theme changes from dark to light and vice versa, by toggling it. \
After page reload, theme remain unchanged. \
It hidden when **Use system theme** enabled in settings modal.

# Settings default values
* Day - 5
* Hour - 17
* Use system theme - off