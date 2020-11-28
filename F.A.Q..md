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

Despite this, it's still something I want to look into someday.  If FreeTube gets to a point where we only have to do small amounts of maintenance and if we're looking for new projects then I can consider looking into this.  Something like this would be extremely time consuming and is not being planned anytime soon.

### Will you consider adding support for services outside of YouTube? (Twitch, Soundcloud, PeerTube, etc.)
There are currently no plans to support services outside of YouTube.  We are committed to creating a complete YouTube experience while also being as private as possible.  There are many things that need to be done to accomplish this and more services will distract us from getting this done.  When FreeTube has become feature complete, which may be a long ways from now, then I can consider new services.  For now, do not expect it any time soon.

### Do you plan on porting FreeTube to other platforms? (Android, iOS, etc.)
I have zero plans to port FreeTube to platforms that are not already supported.  "Porting" would be more of an entire rewrite with a separate code base where I have to develop each feature multiple times for each platform.  For iOS, any effort towards an app would just get it removed from the App Store anyways, which would make it a waste of time.  Android is also a waste of time because you should be using NewPipe if you'd like a similar experience.  I don't see a reason to make an Android app when NewPipe is a very nice equivalent to what I would make anyways.

We _can_ consider support for the Pinephone however, since it is also a Linux device.  This will be later in the future however.

### What is the difference between the Local API and the Invidious API?

In the settings page of FreeTube, you'll notice an option to set your API preference.  The "API" is essentially the group of methods that FreeTube will use to obtain data from YouTube.

The local API is a group of modules created in JavaScript dedicated to perform a specific function within YouTube.  Each module will specialize in performing tasks such as search, video info, and channel information.  All modules within the local API scrape data from YouTube and do not use YouTube's official API to obtain their data.  Some of these modules are maintained by the FreeTube team while others have their own maintainers.

The list of modules used in the local API can be found [here](https://github.com/FreeTubeApp/FreeTube/wiki/Credits#local-api).  Any issues with functionality within FreeTube should be sent to these repositories so that their respective maintainers can push a fix.

The Invidious API is the backend created for the [Invidious](https://github.com/iv-org/invidious) project.  It supports all major features required to use FreeTube.  The biggest difference between the Invidious API and the local API (Besides the developers maintaining it) is that the Invidious API is ran on a server running Invidious and sent over to the client (In this case, it would be FreeTube).  This means that your IP address isn't sent to YouTube to obtain data.  The Invidious server acts as a proxy between you and YouTube.  Updates to the Invidious server also doesn't require an update to FreeTube whereas the local API does require an update.  It can also proxy videos and images, preventing yet another connection to YouTube.  The Invidious API does not support obtaining data from live chat however.

There are multiple public Invidious instances that you can use.  A list of public instances can be found [here](https://instances.invidio.us).  Any issues with these instances need to be forwarded over to the GitHub repository or possibly the instance maintainer.

Because Invidious acts as a proxy (and because multiple users could be using the same instance), it can potentially be slower than the local API.

Regardless of your preference, FreeTube offers the ability to fallback to your non-preferred API, if one of them happens to fail.  This is enabled by default and can be disabled in the settings page if you don't want this enabled.  This is however a very useful feature as it helps make sure that FreeTube is functional in at least one method.
 
### My Virus protection gave a warning when I tried to run FreeTube.  Is FreeTube a malicious application?
No it is not.  Windows and Mac requires that an application is signed by a verified publisher for most applications.  This gives the user a piece of mind that they downloaded the correct program and didn't install anything malicious.  Any good virus protection software will notice if an application isn't signed and will immediately warn the user of such a file.  FreeTube will most likely be scanned during first installation but your virus protection shouldn't find anything.  FreeTube is not currently signed because the licenses to sign applications for Windows are expensive and I'd like to avoid putting a lot of money into the project.  This may change in the future as progress is made but do not be alarmed by any notices from your virus protection.

Those that are concerned with this are welcome to view the source code and build their own packages for installation.