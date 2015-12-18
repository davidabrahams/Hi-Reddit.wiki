**Introduction:**

This is documentation of our team learning goal to have excellent UI and UX. Most of our user testing was done during SLAC during three sessions throughout the semester. We tried to talk to around 10 people each time. Comments on what we did to address feedback are in blue next to feedback with a summary at the end.

We also made attempts to use more complex UI/UX components like transitions, customized list views, and elements that change in real time to make our app appear polished. 

______________________________________________________________________________

**Initial iteration:**

During our first iteration we had not yet built our app, so we showed people paper printouts of what it might look like:

    (images here)

We showed people these images during SLAC and asked them different types of questions. Sometimes we showed people the images and asked them what they thought the app would do, we would also tell them at some point what the premise of the app is and asked them what features they would or would not like. Lastly we had some pointed questions about features we thought we might implement. 

One difficulty that we faced was that a lot of people we talked to had not used Reddit. Additionally many people who did use Reddit didn’t think of themselves as Reddit users because they did not have accounts (even though most people who use Reddit don’t have accounts). This caused people to say things like “if I was a Reddit user, I might like to block the same users I have blocked on the site.” We also had issues where people seemed to just want to make us happy with our idea, not give us real feedback. This was the first time a lot of us had conducted user feedback like this, so it tooks us some time to figure out how to do it well.

**Initial feedback:**

* Add option to type input - addressed: added type in quiet mode
* Option to block specific Reddit users comments - did not add, as later in we found people did not want to log in, also this user said this was something they would want to do “if they were a Reddit user”, despite the fact that they did, in fact, browse Reddit
* Choose if you want snarky/funny/punny/etc? -> no, don’t want that - addressed: did not add personality options
* Get comments by searching body/title instead of comment - did not add this as we found it would give us unrelated comments.
* Change Hi Reddit to sub-Reddit instead, and search sub-Reddit - we did not have time to add this and this would make more sense if our app was useful, not a funny, novelty app
* Add another button maybe to ask another question to bring you back - addressed: this was an issues with our current layout, we didn’t need to have two different frames and the users did not know how to navigate between them, now we have one speech fragment
* Setting for sfw only - no time for this and other people didn’t want to have too many options, also people who said this, thought it might be useful for others, but they probably wouldn’t use a sfw setting
* Be able to view images - did not have time, would be hard to integrate with a clean UI
* See what your subscribed too - did not give option to log in, so there are no subscriptions
* Would not respond to comments in app if given option  - addressed: did not add this feature
* Would like ability to see parent comment/thread  - addressed: can open up thread in another app
* Don’t care about Reddit gold/username - addressed: did not add this info
* Useful for knowledgeable answers -> could go wrong with upvotes - we thought it would be hard to make our app useful, and did not move in this direction
* Could be more useful than Siri if it wasn't snarky - we did not go in this direction
* Option to open parent responses in browser or in app  - addressed: added feature
* Make sure to have type-in option, or quiet mode on screen. - addressed: added feature
* Cycle through responses - no time, but you can say the same thing and you might get a different response now
* See previous responses - addressed: added a history durning the app session 
* Option to save responses + question pair - no time, opted for a more minimalistic app
* Clicking alien to go back to home screen - no home screen
* Settings options - addressed: add some setting that users wanted 
* Get way to search useful versus random - did not add, made our app funny only, not useful
* Option for not logging in  - addressed: did not pursue log in capabilities 
* Click comment to see more options like looking at parent, upvote etc  - addressed: added feature

**What we did to address this feedback:**

At this point, we were only showing people printouts of what our app might look like and asked them questions about what they expected it to do, or what they might want it to do. 

The app seemed to make more sense to users once they understood that our intention was for the app to be funny not useful. Some people wanted options to upvote comments, but on a whole people were hesitant to log in and did not want to have to do this to use the app. Some features we considered, like being able to respond to comments, were not things users found useful. A few people wanted to be able to narrow by subreddit, but these users thought that this feature would help out the more ‘useful’ app versus the ‘amusing’ app. Seeing as more people we talked to responded more positively to the ‘amusing’ app we decided sideline this goal.

The setting people wanted the most was quiet mode, and generally, people did not want to be bogged down by two many settings. When prompted some people thought that they might like to save comments they found funny, but no one brought this up on their own and generally there was not a lot of enthusiasm regarding this.

Another major change was switching from possibly having two fragments, one where you speak and one where you view comments, to having a single, unified, fragment.

This was a flow that we had in mind before conducting these initial interviews:

    (images here)

At this point, we thought user wanted to log in to upvote or downvote. So we set our first page to be an intro and log in page. 
___________________________________________________________________________

**11/18/2015:**

This is an example of how our app looked when we showed it to people during our second feedback session:

    (images here)

**Feedback:**

* Didn’t know that it wasn’t listening +1 - addressed: added a clearer listening indicator 
* The logo maybe doesn’t need to be there. - addressed: removed initial logo out
* Response text should be centered better - addressed: fixed margin error
* They’re not using it to ask questions - addressed: it more useful at this point to get amusing context about any topic than it is as getting an answer
* They made it talk to itself - addressed: fixed bug
* If they ask the same question they maybe want a different answer +1 - addressed: randomness added
* Quiet mode +1 - addressed: added feature
* Get rid of bar if there no options stuff - addressed: action bar removed
* Microphone not ‘toggle listening’ - addressed: fixed
* Would not upvote or downvote ever, would like to open the page maybe though +1 - addressed: changed to opening reddit in new tab and abandoning plans to add upvote/downvote capabilities
* Add log in later on (not in the first screen) if we add it - addressed: generally people were very wary about being asked to log in, some saying that they would “immediately uninstall the app” if asked to log in, so we chose to allow people to log in as it seemed users did not want it
* Names: Ask me anything (AMA) Ask Snoo Anything for Reddit - addressed: changed name
* Hot word, not button - we got a lot of different opinions on this, more people did not want a hot word, so we decided not to make it voice activated. Also found that it'd be difficult to implement
* Have a prompt explaining it maybe (or in download description) - addressed: added info page
* Maybe have it direct you your reddit app - addressed: this is an automatic feature with some Reddit apps, we know Reddit is Fun works with our app and when you click on the link it gives you the option to open it up in the app or in your browser 
* It needs to stop reading when you click close - addressed: fixed bug
* If we have a setting button it should do something - addressed: took out settings button
* Have a buy us coffee button - nah
* People always press button to stop listening - addressed
* Maybe it doesn’t read it back - addressed: added a quiet mode
* Kind of likes the opening screen - more people didn’t like or were confused by it
* Open up full thread in app - a better, more liked option seemed to be opening it in a browser or other Reddit app
* Don’t use the word toggling - addressed: changed to pictorial, not word system
* Does not want it to pop up randomly - addressed: no hot work
* Button text could change - addressed: changed to pictorial, not word system
* Didn’t realize they were reddit comments - addressed: added info page
* Wasn’t sure what she would use it for - addressed: added info page

**What we did to address this feedback:**

After this stage, one major decision that we made was to stop pursuing having a hot word, at least one outside of the app. People did not like this idea, saying that did not want to the app to randomly pop up. One big issue with this is that because many of the comments are NSFW, if the app starts without their knowing and reads aloud something. More people were open to the idea having a hot word once you are in the app, but again, this was not something everyone wanted.

This phase also helped us narrow down on features we wanted.

After this feedback session we thought this was a better flow:

    (images here)

We initially designed our app by asking user to sign in with reddit in the first place. But after I learned to think in the top level, I found out that by making sign in optional and only asking user to sign-in when we have to(that is, when user wants to upvote or downvote) will be more convenient to user. And finally, we learned that user may not ever want to log in, so just get rid of the feature.

Also, by performing usability tests, we figure out some user cases that is important to our app design. Some of our user may want to use our app in a relatively quiet place. Based on that, we decide to incorporate quiet mode to our app.

Our users does not show great interests in upvoting and downvoting according to our usability tests, instead, the user want to open the comment to see the context. Besides, some user said they don’t like to log in at all. So we decided to remove log in as part of our app flow. Thus, we decided to replace upvoting and downvoting with opening the comment on website.
____________________________________________________________________________

**12/2/2015:**

This is an example of how our app looked during our last feedback session:

    (images here)

During this feedback session a lot of people were just playing with our app and were distracted by it instead of giving us a lot of useful feedback. One of our main goals was to finalize what features we would add. At this point the settings button in the bottom right is not actually clickable.

**Feedback:**

* Maybe if you say “Hi Reddit” or “hello” it has some pre programed response, like “Hello, ask me anything!” - addressed: added feature
* Want to be able to favorite it - did not have time to add this feature
* Shake to get something random +1 - addressed: added feature
* Want it to scroll up - addressed: added feature
* Save favorites, want what they said to be saved as well, you can go into the settings to looks at your favorites - did not have time to add this feature
* Does want to be able to open the reddit thread +2 - addressed: added feature
* Wants it to give an actual answer to the questions - at this point we are too far down the path of making our app funny not useful
* Quiet mode is most important setting - addressed: added feature
* Save- via heart maybe - again, no time
* Swipe through the comments - addressed: added ability to scroll up
* Title of thread, maybe whole thread (maybe in app) - addressed: added ability to open up thread
* More space to read things could be good if you show the full thread - addressed: made thread open out of app
* Maybe you could ask it for threads - addressed: added feature
* Show images and gifs - no time to add this feature
* Link you to videos - no time

**What we did to address this feedback:**

At this point, we have a relatively long feature list in our backlog, but we don’t have much time left for the class. So we decided to work on several most popular features, namely, quiet mode, shake to get something random (no one on our team thought of this idea - we got it entirely from people during these user interviews), upvote sorting and scroll view. We also fixed all the major bugs that we found along the way. One problem we had is that although upvote sorting provides more interesting results, it is unexpectedly slow. One thing we could do to improve the speed is to have a server to handle it in a nested asynctask. Though we did implement this, and it is somewhat faster, it is still slow. To balance between the improved feedback quality and the increased waiting time for user experience, we allowed the user to change this setting in the info page. Initially the app is in the fastest (non-optimized) mode, so users don’t become discouraged right away if the app takes time to load a response.

After this feedback session we thought this was a better flow:

    (images here)

During our final iteration, we found that shake is a new and popular interaction that our users enjoy. Also, we observed that sometimes it is difficult for the user to generate questions by themselves. 

Also, we design the position of our buttons according to the mobile handedness graph. To make it clear, we overlap our app with the mobile handedness graph in the following image.

    (images here)

As we can see, all of our buttons are placed relatively low on the screen for single handedness. And our major button, the listening toggler is placed in the green area, where both right hand and left hand feel comfortable. The two setting buttons are placed on the lower right place, and info button is placed on the lower left area. We cannot place all them onto the green area since that is the place for listening toggler, so we place them in the second most comfortable place.
______________________________________________________________________________

**Final App:**

This is our final app:

    (images here)

It includes settings for quiet mode, user inputted text (instead of spoken), shake mode, and options for optimizing by upvotes (in the info page). We allow the users to control the settings in the main speech fragment to simplify the app. We felt that if we added these into a setting section it would make the app feel more complicated. We also added an info page because some people were confused about exactly what the app was doing. They said that if they had chosen to download it and had read about it on the app store this wouldn’t be an issue, but to be sure we included it. 

Another major feature we added was scrolling so the users can see their past results along with nice animations. Lastly error messages are displayed within the app like comments to improve the flow of the app when errors do arise (like lack of wifi, no speech response, or lack of reddit comments).

We also spent a lot of time near the end of development trying to ensure that our app would not crash and that all errors were handled as gracefully as possible. This is also an important aspect of UI/UX.