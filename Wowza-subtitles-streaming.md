## in order to be able to stream from wowza with subs there are several steps to do:

**1. configure wowza subtitles provider**

go to Wowza installation dir and edit conf/Application.xml and set the <VODTimedTextProviders> to the subtitles format u wish to work with(can use more than one)

`<VODTimedTextProviders> `
`vodcaptionprovidermp4_3gpp,vodcaptionproviderttml, vodcaptionproviderwebvtt </VODTimedTextProviders>`

**2. configure wowza VOD instance to support closed captions sources**

go to your wowza engine manager http://LocalWowza:8088/

choose the vod app instance and click the edit button.

then select any of the closed caption sources your interested in.

save and restart the instance

**3. managing subtitles content**

in order to stream a video file with its subtitles file, the video file and the subtitles file should sit under the same path and have the exact same name except the file ending (e.g /home/content/sample.mp4 , /home/content/sample.srt)


