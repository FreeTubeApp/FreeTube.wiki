### What makes FreeTube "private"?
FreeTube is private in the sense that it doesn't track your viewing habits or make a profile based on your interests.  FreeTube does not learn based on your subscriptions or searches.  FreeTube stores your subscriptions (as well as other information such as history and favorites) locally to prevent it from being sent anywhere for analytics.  FreeTube also does not require an account or signup to use.

YouTube tracks your views through their player.  By avoiding their player, you can watch YouTube without YouTube tracking that you've watched a video.

Because you must connect to YouTube to stream the video, your IP is sent to their servers.  It is recommended that you use some sort of VPN (or you can use the built in proxy settings) in order to avoid having your IP sent to YouTube servers.

### Can I import my YouTube subscriptions over to FreeTube?
Yes!  You can head over to the [importing your YouTube subscriptions](https://github.com/FreeTubeApp/FreeTube/wiki/Importing-Your-YouTube-Subscriptions) page to learn more.

### FreeTube doesn't load videos and/or can't find any videos (subscriptions or search) with the local API. It only displays Error 429. Why?
The most likely reason is that you are getting rate limited by YouTube. This happens when you use the program extensively and make a lot of request to YouTube in a short period of time. For example reloading hundreds of subscriptions or reloading a video very often. If you have a lot of subscriptions, you should switch to the usage of the RSS feed in the settings. When you are rate-limited you have to sit it out (at absolute worst it should take 24h), solve the Captcha provided on YouTube's website or use a VPN (easiest solution) / different network.

### I hate Electron.  Why can't you use literally anything else?
I understand the frustration that some of you have.  Electron has become overused and over relied on for a lot of projects.  This results in many projects being very resource heavy even for simple tasks.  I personally agree that more projects should put the effort into more native solutions.  I'll try to give my reasoning as to why I use Electron versus something else.

I believe that privacy should be accessible to as many people as possible, regardless of where they are at in the privacy spectrum. In order to accomplish this with FreeTube, this means that it needs to be cross platform.  I work on FreeTube in my free time, and I'm mostly the only person that works on this.  For this project, Electron is the only realistic solution in order for a one man show to cater to as many people as possible.

Looking at the amount of people that download FreeTube, this proves to me that I've made the right choice.  Windows users account for roughly 50% of all FreeTube downloads.  I can easily say that a native solution would end up being Linux only and I would end up dropping support for half of my users.

Despite this, it's still something I want to look into someday.  My plan is to get FreeTube into a feature-complete state where I only have to do simple maintenance to it.  This will likely take a year or two, but when I get to that point, then I will consider a rewrite into a native application.  
 
### My Virus protection gave a warning when I tried to run FreeTube.  Is FreeTube a malicious application?
No it is not.  Windows and Mac requires that an application is signed by a verified publisher for most applications.  This gives the user a piece of mind that they downloaded the correct program and didn't install anything malicious.  Any good virus protection software will notice if an application isn't signed and will immediately warn the user of such a file.  FreeTube will most likely be scanned during first installation but your virus protection shouldn't find anything.  FreeTube is not currently signed because the licenses to sign applications for Windows are expensive and I'd like to avoid putting a lot of money into the project.  This may change in the future as progress is made but do not be alarmed by any notices from your virus protection.

Those that are concerned with this are welcome to view the source code and build their own packages for installation.