### 20.7.16: Begin Iteration 4!!!

Moty - documnetion  
Din - problem delay capture (with Nir)  
Oldwisenir\Nir- other system + problem delay capture  
CodeJjang\Aviad - Rabbit MQ  
Moshe - fix frame caption time  
Alexsander will updated by CodeJjang what expect this iteration  

**************************************************
### 21.7.16: Code review day with Jonatan.

מוטי:  
 התחלתי לעבוד על הדוקומנטציה, רוצה לסנכרן את ה SUBTITLES.  
דין:  
אתמול עבד על לפתור את בעיית ה DELAY ב - CAPTURE.  
ניר:  
 אתמול סידר GIT, היום CODE REVIEW.  
אביעד:  
 אתמול עבדתי על להכניס ראביט וסנכרן את אלכסנדר, והיום מכניס ראביט. בגדול צריך גם לטפל בזה שג'ובים יכולים עכשיו לחזור על עצמם אם הם נכשלו.  
משה:  
אתמול סידרתי את הזמנים ב CAPTIONS. היום מנסה להגדיר את המיקום של ה captions ליד הוידאו עצמו.  

**************************************************
### 24.7.16: 17th of Tammuz.

Moty (motyros): Shareable EsLint configs + getting into the new Rabbit MQ.  
Din (dinzone): Capture bug - video corrupted when killing ffmpeg.  
Nir (Oldwisenir): Capture bug - delay between ffmpeg.  
Moshe (moshesharon): Find where to put captions file + refactor captions job to adjust the new Rabbit MQ (with Moty).  

**************************************************

### 26.7.16

Moshe (moshesharon) : wait for moty to work on captions.  
Moty (motyros) : system support.  
Nir (Oldwisenir) : protecting us.  
Aviad (CodeJjang) : testing for the consumer.  
Din (dinzone) : work on ffmpeg clean up.  
liran : update the presentation - add how we will search data with many DB


**************************************************

### 27.7.16

Moshe (moshesharon) :  subtitle access in video element UI side  
Moty (motyros) :  piu piu  
Nir (Oldwisenir) : piu piu  
Aviad (CodeJjang) : consumers tests  
Din (dinzone) : adding metadata to video object on capturing  
liran : ???


**************************************************
### 28.7.16

Aviad: Yesterday worked on testings to consumer, also working on it today.  
Din: Yesterday started a task on figuring out video start & end time, also working on it today.  
Klinger: Yesteday wrote tests, also today.  
Moshe: Yesterday started a task on extracting captions data on UI, also today.  

**************************************************
### 30.7.16

Din: other system support and a task on figuring out video start & end time  . 
Klinger: other system support.  
Moshe: Yesterday finish extracting captions data on UI with standard movie mp4, today check it on mpeg-dash protocol.  

**************************************************
### 2.8.16
Moty (motyros) : Working on integrate the RabbitMQ in the capture + Fix the Captions service.  
Din (dinzone) : Capture refactor (redesign) to save file as '.ts' and after that convert to '.mp4'.  
Nir (Oldwisenir) : Change the StreamingSource schema to use replay-schemas + Start investigation the Circles.  
Aviad (CodeJjang) : Continue working on the query API.  


**************************************************

### 3.8.16

Moshe (moshesharon) : Worked on authentication, today captions and captions with kaltura.  
Moty (motyros) : Yesterday worked with Din on _RelativePath_ "Hot-Fix", today write a Mongo init script + **hope** to finally work with Moshe on captions.  
Nir (Oldwisenir) : Yesterday changed the streaming source schema and move it to replay-common,today check about flavors, cycles with liran.  
Aviad (CodeJjang) :  Yesterday finished part of the api's searches, today sit with Liran about change the tags + working on times and geographic search.  
Din (dinzone) :  Yesterday worked on _RelativePath_ "Hot-Fix" + [Other system support](https://github.com/linnovate/replay-api/issues/99) + system crash... Today: Video-recorder refactor.  
Liran (liran100) : Cycles discussion + API flow discussion + environment init.  


**************************************************

### 4.8.16

Moty: finished MongoInit sample data execution. run BUS flow combining caption service.  
Din: Extracted FFmpeg wrapper to replay-common. dividing Video recorder capture and convert logics to 2     different microservice.  
Nir: video bounding polygon service. and merging it to BUS flow.  
Aviad: Yesterday change Queries logic and order from UI. continues Queries changes.  
Moshe: Exited from Eyjpt. works on caption asset of kaltura and bind it to a media asset.  
Liran: Circles . learn promises. setting a global elastic and mongo.  


**************************************************

### 7.8.16

Moty: last time: finished MongoInit (for videoRecoder) , now you can install global. today- integrate videoRecorder to queues system(work with Din) and begin integrate captions to queues .  
Din: last time: ffmapeg service to packege and improve his events. today- install Rabbit MQ and solve problems of videoRecorder on queues system(with Moty), and check parser stanag. in his backlog: manipulation on video- data converter, and ext.  
liran: fix local mongoDB , learn sails. learn mocha test. create temporary mongo and elsatic on azure sync with Eliran about create servers.  
Moshe: today: insert the caption on Kaltura.  
Nir: half day support other system.  
Aviad: half day study.   
Alexander: ?

**************************************************

### 8.8.16

Moshe (moshesharon) : unknown.  
Moty (motyros) : today work on caption, **hope** with moshe.  
Nir (Oldwisenir) : work on video-bounding-service and replace to geo json where it needed.  
Aviad (CodeJjang) : check on adfs + sharing knowledge on the api, check the elastic and mongo on the cloud.   
Din (dinzone) : work on the flow of the stanag and check if it work.  
Liran (liran100) : ???  


**************************************************

### 9.8.16
**Moty (motyros) :** Yesterday finished the caption RMQ integration with Moshe (+ elastic-init).  
Today Check the option to put the caption file on the Kaltura file system.  
**Din (dinzone) :** Yesterday worked on the flow of Stanag.  
Today continue + help to Dolev.  
**Nir (Oldwisenir) :** Yesterday update schema to use GeoJSON object + other system...  
Today continue to check the GeoJSON + test Mongo & Elastic on Azure + polygons something... (Leaflet something).  
**Moshe (moshesharon) :** Yesterday finished the caption RMQ integration with Moty.  
Today work on other project.  
**Dolev (dolev) :** Setup computer, git and environment + Learn git.  
**Aviad (CodeJjang) :** ???  
**Liran (liran100) :** ???  

**************************************************

### 10.8.16
**Moty (motyros) :** yesterday help dolev to lift his environment, worked on captions, today continue work on captions.  
**Din (dinzone) :** yesterday work on stanag flow, today the same and maybe split the video recorder.
**Nir (Oldwisenir) :** yesterday little worked on mongo server+bounding polygon and a lot of system support,
today sit with moty and sit with din about their missions.  
**Moshe (moshesharon) :** ??  
**Dolev (dolev) :** yesterday lift the environment and tried to understand the projects, today learn.  
**Aviad (CodeJjang) :** ???  
**Liran (liran100) :** today learn how to do tests with mocha and debug with moity, and learn sails.  

### 11.8.16
**Moty (motyros) :** Working on creating captions to the streaming process.  
**Din (dinzone) :** Yesterday worked on integrating stanag, today working on splitting the video recorder.  
**Nir (Oldwisenir) :** Yesterday started to plan how to get rid of Kaltura, today working on adaptive streaming.  
**Moshe (moshesharon) :** Yesterday was trying to make the uploading of captions to Kaltura to work.  
**Dolev (dolev) :** Today worked on the self studying project, as well as today.  
**Aviad (CodeJjang) :** Yesterday & Today working on attaching videoId to VideoStandard 0.9 metadatas (metadatas without videoId).  
**Liran (liran100) :** Learning sails and fixing the PC.  
**Eliran (eliranbarnoy) :** Yesterday setup Kubernetes, Jenkins, Rancher, Mongo, RabbitMQ, Elasticsearch and today working on configuring RabbitMQ.  


### 16.8.16
**Moty (motyros) :** Completing the captions service to the streaming process, with testings.  
**Nir (Oldwisenir) :** Today sitting with Noy from ICU to understand Circles.  
**Dolev (dolev) :** Yesterday finished the chat project, and today learning Sails.  
**Aviad (CodeJjang) :** Yesterday finished AttachVideoToMetadata Service with basic tests, today I'm adding few complicated tests case.  
**Liran (liran100) :** Setting up the environment and configuring a working server for Eliran.  

==================================================================

### 22.8.16
**Moty (motyros) : check ts tool
**Nir (Oldwisenir) : fix read me document
**Dolev (dolev) : install full environment on the pc, and raise exceptions 
**Aviad (CodeJjang) : fix read me document 
**Liran (liran100) : organize the tasks in zenhub
