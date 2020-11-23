# Quick Action for setting the file timestamp based on EXIF Creation Date data

## The production script

```bash
processImages() {
    while read -r filename; do
        extractExifCreationDate
        reformatCreationDate
#         setTimeStampToExifCreationDate
    done
    
#     showDialog "Done" "Files now using EXIF date"
}

extractExifCreationDate() {
    exifCreateDateUTC=$(mdls -raw -name kMDItemContentCreationDate "$filename")

    showDialog "$filename" "\\\"$exifCreateDateUTC\\\""
}

reformatCreationDate() {
    # '%'  Deletes shortest match of $substring from back of $string.
    local -r noTimeStamp="${exifCreateDateUTC% +*}"

    # '%'  Deletes shortest match of $substring from back of $string.
    # '##' Deletes longest match of $substring from front of $string.
    local -r lastColonToDot="${noTimeStamp%:*}.${noTimeStamp##*:}"

    local -r noColons=${lastColonToDot//:}
    local -r noHyphens=${noColons//-}
    local -r noSpaces=${noHyphens// }
    touchFormattedCreateDate=$noSpaces

    showDialog "$filename" "\\\"$touchFormattedCreateDate\\\""
}

# setTimeStampToExifCreationDate() {
#     touch -ct $touchFormattedCreateDate "$filename"
# }

showDialog() {
    osascript <<-EndOfScript
    display dialog "$2" with title "$1"
EndOfScript
}

processImages

exit 0```

## Add to Automator
1. Open Automator
2. New Document
3. Quick Action
4. Search and select "Run Shell Script"
5. Drag "Run Shell Script" action to right side of window
6. Add code above into action
7. Save QuickAction

## Major touchpoints

1. CLI tool for extracting image meta data like EXIF on OS X
   mdls
2. How to run script in Automator
3. Code -> Test -> Fix loop with Automator
4. How to debug with Automator and Bash using osascript
5. String manipulation in bash
   Needed since OS X's touch doesn't support the -d switch like Gnu does



Q: Where does Automator store Quick Actions?
A: ~/Library/Services


## Quick chat with Craig about it

b1tb4ng  1:56 PM
A while back I created an Automator Quick Action to convert HEIC to JPG. It seems arbitrary which type the phone spits out when I air drop images from my phone to the macbook. But the Quick Action allows converting HEICs just by sorting, selecting, and one right click menu in the Finder. Unfortunately, when I do this it resets the timestamp on the file. So today I went about creating a Quick Action that resets the date to the EXIF Creation Date in the jpeg file. There’s nothing built in for that. Holy shit what a rabbit hole. Two hours later…


1:59
It’s really nice to have, but it sucked in three major ways:

1. Bash
2. Shell commands on OS X are different than Linux. Gnu’s `touch` has a `-d` that eliminates lines 11-15 above.
3. The Automator has a tiny little dialog box that you paste the script into. Remember script steps in DTS packages?



## Samples of actual runs and testing

`/Users/peteyoung/article_images/motherboards/IMG_2021.jpg
202008222053.07`

```sh
touch -ct "202008222053.07" "/Users/peteyoung/article_images/motherboards/IMG_2021.jpg"
```

```
λ ~/article_images/motherboards: mdls IMG_2020.jpg  | awk '/^kMDItemContentCreationDate / { print $3 " " $4 }'
2020-08-22 20:53:03
```

```sh
# test some bash string manipulation
exifCreateDateRaw="2020-08-22 20:53:03"
echo ${exifCreateDateRaw//:/-}
```

```
λ ~/article_images/motherboards: mdls IMG_2020.jpg
kMDItemAcquisitionMake             = "Apple"
kMDItemAcquisitionModel            = "iPhone 11"
kMDItemAltitude                    = 216.3924122310306
kMDItemAperture                    = 1.69599381283836
kMDItemBitsPerSample               = 32
kMDItemColorSpace                  = "RGB"
kMDItemContentCreationDate         = 2020-08-22 20:53:03 +0000
kMDItemContentCreationDate_Ranking = 2020-08-22 00:00:00 +0000
kMDItemContentModificationDate     = 2020-08-22 20:53:03 +0000
kMDItemContentType                 = "public.jpeg"
kMDItemContentTypeTree             = (
    "public.jpeg",
    "public.item",
    "public.data",
    "public.image",
    "public.jpeg",
    "public.content"
)
kMDItemCreator                     = "13.4.1"
kMDItemDateAdded                   = 2020-09-24 15:36:53 +0000
kMDItemDateAdded_Ranking           = 2020-09-24 00:00:00 +0000
kMDItemDisplayName                 = "IMG_2020.jpg"
kMDItemEXIFVersion                 = "2.3.1"
kMDItemExposureMode                = 0
kMDItemExposureProgram             = 2
kMDItemExposureTimeSeconds         = 0.01666666666666667
kMDItemFlashOnOff                  = 0
kMDItemFNumber                     = 1.8
kMDItemFocalLength                 = 4.25
kMDItemFocalLength35mm             = 26
kMDItemFSContentChangeDate         = 2020-09-24 15:36:54 +0000
kMDItemFSCreationDate              = 2020-09-24 15:36:53 +0000
kMDItemFSCreatorCode               = ""
kMDItemFSFinderFlags               = 0
kMDItemFSHasCustomIcon             = (null)
kMDItemFSInvisible                 = 0
kMDItemFSIsExtensionHidden         = 0
kMDItemFSIsStationery              = (null)
kMDItemFSLabel                     = 0
kMDItemFSName                      = "IMG_2020.jpg"
kMDItemFSNodeCount                 = (null)
kMDItemFSOwnerGroupID              = 20
kMDItemFSOwnerUserID               = 502
kMDItemFSSize                      = 3487305
kMDItemFSTypeCode                  = ""
kMDItemGPSDestBearing              = 144.2568511552928
kMDItemHasAlphaChannel             = 0
kMDItemImageDirection              = 144.2568511552928
kMDItemInterestingDate_Ranking     = 2020-09-24 00:00:00 +0000
kMDItemISOSpeed                    = 400
kMDItemKind                        = "JPEG image"
kMDItemLastUsedDate                = 2020-09-24 15:37:09 +0000
kMDItemLastUsedDate_Ranking        = 2020-09-24 00:00:00 +0000
kMDItemLatitude                    = 33.01081111666667
kMDItemLogicalSize                 = 3487305
kMDItemLongitude                   = -97.24739666666666
kMDItemMeteringMode                = 5
kMDItemOrientation                 = 1
kMDItemPhysicalSize                = 3489792
kMDItemPixelCount                  = 12192768
kMDItemPixelHeight                 = 4032
kMDItemPixelWidth                  = 3024
kMDItemProfileName                 = "Display P3"
kMDItemRedEyeOnOff                 = 0
kMDItemResolutionHeightDPI         = 72
kMDItemResolutionWidthDPI          = 72
kMDItemSpeed                       = 0.07260990135018412
kMDItemUseCount                    = 3
kMDItemUsedDates                   = (
    "2020-09-24 05:00:00 +0000"
)
kMDItemWhiteBalance                = 0
```

`mdls -raw` vs `mdls | awk`

```
mdls -raw ~/article_images/cpu-collection/IMG_3269.jpg

mdls -raw -name kMDItemContentCreationDate ~/article_images/cpu-collection/IMG_3269.jpg
2020-11-18 15:52:50 +0000

mdls ~/article_images/cpu-collection/IMG_3269.jpg | awk '/^kMDItemContentCreationDate / { print $3 " " $4 }'
2020-11-18 15:52:50

mdls -raw -name kMDItemContentCreationDate ~/article_images/cpu-collection/IMG_3269.jpg
2020-11-18 15:52:50 +0000

date -f'%F %T %z' -j "$(mdls -raw -name kMDItemContentCreationDate ~/article_images/cpu-collection/IMG_3269.jpg)"
Wed Nov 18 09:52:50 CST 2020
```

## Resources
* [mdls on OSX Not reporting UTC Time zone adjustment](https://stackoverflow.com/a/26707265)
* [macOS Quick Action to rename photos and videos by timestamp](https://paulgalow.com/macos-quick-action-rename-photos-videos-timestamp)
* [Advanced Bash-Scripting Guide: Manipulating Strings](https://tldp.org/LDP/abs/html/string-manipulation.html)
* [Just use jhead instead](https://www.sentex.ca/~mwandel/jhead/usage.html)