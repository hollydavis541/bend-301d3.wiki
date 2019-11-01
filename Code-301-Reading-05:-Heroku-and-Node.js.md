**What is Heroku?**
Heroku is an open source cloud server that can host your Node.js application. 

**What is Node.js?**
Node.js is a JavaScript framework for creating servers which can then, for instance, allow you to make use of various [APIs](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6a-SQiI4RtIwuOrLJGnel0r).  Node.js allows you to execute JavaScript independent of the browser environment. 

[Twitter Bot Tutorial Playlist](https://www.youtube.com/watch?v=RF5_MPSNAtU&list=PLRqwX-V7Uu6atTSxoRiVnSuOn6JHnq2yV): This 9-video playlist is really helpful and this guy's energy/silliness makes them fun to watch :)

[Video #4 in the series](https://www.youtube.com/watch?v=7-nX3YOC4OA&list=PLRqwX-V7Uu6atTSxoRiVnSuOn6JHnq2yV&index=4) sets up what the Twitter bot will be doing. After installing node, setting it up, and connecting to the Twitter API, you can then issue commands to the Twitter API which he puts into 3 categories: 
- a get() command - you could do a search of tweets by hashtag, user, location etc.
- a post() command - posting your tweets to twitter
- a stream() command - a continuous connection with twitter (node to API: "whenever something happens I want you to tell me about it"); you can assign certain kind of events to the stream (e.g. someone mentioning you in a tweet)

And then the next video in the series goes into how to set up a twitter bot, but setting up time intervals for posting. Cool!