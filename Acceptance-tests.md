## Taking a picture

| Test Steps | Expected Results | Actual Results | Status |
|:----------------:|-----------------------|------------------------------|------------------|
| Open Simple Camera application | Opens | Opens | Pass |
| Press shutter button | Picture taken | Picture taken | Pass |



## Taking a video

| Test Steps | Expected Results | Actual Results | Status |
|:----------------:|-----------------------|------------------------------|------------------|
| Open Simple Camera application | Opens | Opens | Pass |
| Press video mode| Video preview is displayed | Video preview is displayed | Pass |
| Press record button to begin recording | Video recording starts | Video recording starts | Pass |
| Press record button to end recording| Video recording ends with video saved in media | Video recording ends with video saved in media | Pass |



## Open options

| Test Steps | Expected Results | Actual Results | Status |
|:----------------:|-----------------------|------------------------------|------------------|
| Open Simple Camera application | Opens | Opens | Pass |
| Press the gear icon | Options open | Options open | Pass |
| Toggle an option | Option toggled | Option toggled | Pass |
| Save options | Option saved and options are closed | Option saved and options are closed | Pass |



## Open last media

| Test Steps | Expected Results | Actual Results | Status |
|:----------------:|-----------------------|------------------------------|------------------|
| Open Simple Camera application | Opens | Opens | Pass |
| Press last media | Last media opens | Last media opens | Pass |


## Filters

[id = 6](https://github.com/milaroisin/xena-camera-390/issues/6)

| Test Steps | Expected Results | Actual Results | Status |
|:----------------:|-----------------------|------------------------------|------------------|
| Open Simple Camera application | Opens | Opens | Pass |
| Press shutter button | Picture taken | Picture taken | Pass |
| Press the gear icon | Options open | Options open | Pass |
| Open filter UI | Filter UI opens | Filter UI opens | Pass |
| Select a filter | Preview of original picture with filter | Sample picture in place to apply filters instead of original picture | Fail |
| Save picture | Filter UI closes and application returns to camera preview with picture saved | Able to return to camera preview using the phone's physical back button, but picture is not saved due to the fact that a sample picture was used and not an actual one | Fail |



## Voice activation
[id = 17](https://github.com/milaroisin/xena-camera-390/issues/17)

| Test Steps | Expected Results | Actual Results | Status |
|:----------------:|-----------------------|------------------------------|------------------|
| Open Simple Camera application | Opens | Opens | Pass |
| Press on voice activation detection |  Voice activation turns on | Voice activation turns on | Pass |
| Say keyword | Picture is taken | Picture is taken | Pass |

## Geotagging
[id = 21](https://github.com/milaroisin/xena-camera-390/issues/21)

| Test Steps | Expected Results | Actual Results | Status |
|:----------------:|-----------------------|------------------------------|------------------|
| Open Simple Camera application | Opens | Opens | Pass |
| Press on settings | Settings open | Settings open | Pass |
| Toggle geotagging | Geotagging is turned on | Geotagging turns on | Pass |
| Close settings | Settings closed and saved | Settings closed and saved previous state (both online and offline) | Pass |
| Take picture | Picture taken with geotag applied to it | Picture submenu prompts global map to pin geotag location (both online and offline) | Pass |

## QR Scanner
[id = 67](https://github.com/milaroisin/xena-camera-390/issues/67)

| Test Steps | Expected Results | Actual Results | Status |
|:----------------:|-----------------------|------------------------------|------------------|
| Open Simple Camera application | Opens | Opens | Pass |
| Select QR icon | Opens | Opens | Pass |
| Rectangle viewfinder UI opens | Opens | Opens | Pass|
| Phone Number QR recognition | Shows stored phone number | Shows stored phone number | Pass |
| Embedded email address | Displays embedded email address | Displays embedded email address | Pass |
| YouTube Link QR Recognition | Shows YouTube URL Address | Shows YouTube URL Address | Pass |



