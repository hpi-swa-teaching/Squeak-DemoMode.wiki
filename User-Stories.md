**Overview of Userstories and their priority**


***
due 2015-05-19

| Priority        | Userstory           | Complexity | Details  | 
| ------------- |:-------------:| -----:|------:|
| 1      | enable/disable Demo mode |  2 | User can en/disable the demo mode via a UI Interface. ||
| 2 | scale fonts | 4 | after enabling the demomode the font scales bigger in all windows without having to reopen them. On disable they scale back in the same way.|
| 3 | show hit keys | 6 | At the top the last pressed key gets displayed.|
***
due 2015-05-26

| Priority        | Userstory           | Complexity | Details  | 
| ------------- |:-------------:| -----:|------:|
|4 | scale mousepointer | 5| the mousepointer gets bigger after enabling demomode and scales back to normal on disable.| 
|5 | show clicks | 3 | highlight mouseclicks with translucent circle.|
|6 | 3 Button UI | 4 | Enable 3 types of demomode via UI: off, small, large
|7|show key combinations| 4 | Not only show last key pressed but also key combinations (combination + resulting character) .|

***
due 2015-06-02

| Priority        | Userstory           | Complexity | Details  | 
| ------------- |:-------------:| -----:|------:|
| 8 | visualize clicks with squeak color| 2 |Highlight the mouseclicks in squeak with the squeak color matching that click|
| 9 | finish show key combinations| 5 | see prio 7 |
| 10 | finish scale mousepointer | 3 | see prio 4 |
| 11 | animate clicks | 2 | ...using the [animation package](https://www.hpi.uni-potsdam.de/hirschfeld/trac/SqueakCommunityProjects/wiki/animations) |

***
due 2015-06-09

| Priority        | Userstory           | Complexity | Details  | 
| ------------- |:-------------:| -----:|------:|
|12| scale windows | 6 |  |
|13| prettify display of keystrokes | 6 | make the displayed keystrokes look like keyboard chiclets (maybe fade them out | 
|14| enable/disable keystroke display | 1 | a button of some sort which enables/disables the keystroke display|
|15| spike screencast | 5 | |

***
*due 2015-06-16*

| Priority        | Userstory           | Complexity | Details  | 
| ------------- |:-------------:| -----:|------:|
|16| style UI| 5 | style Demomode UI to fit Autotestrunner| 
|17| Menueintegration| 2 | integrate the Demomode in the Applicationmenue|
|18| Hotkeys | 3 | use $MODIFIER+KEY to start/stop screencast and modify the UI accordingly|

***
*due 2015-06-23*

| Priority        | Userstory           | Complexity | Details  | 
| ------------- |:-------------:| -----:|------:|
|19| Screencast on morph| 5 | the user should be able to select via a button/hotkey to start a screencast on either the whole image (default) or a special morph (via selection before/after the invocation of screencast start). **Acceptance criteria:** 1: choose mode for screencast (special morph/image via button/hotkey); then start screeencast; stop it|
|20| mousepointer in screencast| 5 | show mousepointer in screencast
***
*Future Userstories*

| Priority        | Userstory           | Complexity | Details  | 
| ------------- |:-------------:| -----:|------:|
|-| screencast capability| 10 | enable the user to start a screencast of the squeak image for demos|
|-| scale demomode fonts on DPI | 6 | depending on the screen DPI the font sizes should scale differently|
|-| nice mousepointer | - | scale mouspointer with better resolution/ anti aliasing (look at etoys project)|
|-| disable hardwarecursor| - | don't use hardware cursor|
|-| screencast -> video| - | render the captured screencast to a common videoformat inside squeak for usage in presentations etc|
|-| play Screencast again | - | have an option to replay the Screencast|