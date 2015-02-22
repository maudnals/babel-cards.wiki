Babel Cards project's UX guidelines are a central node of the projet: they are a basis for **UI and app structure** decisions, but they also help **refining the secondary features**.
Those guidelines keep evolving, and are born from 2 main sources:  
* Best UX & Design practices  
* Targeted research: user research, personas and benchmark, that are specific to Babel Cards.  

----  

### Global UX guidelines

They mostly come from the [Android design practices](http://developer.android.com/design/get-started/principles.html), and from _100 Things Every Designer Needs to Know About People_, by Susan Weinschenck.  
To just quote a few principles:
* **Consistency**  
What looks the same should act the same. To some extent, this is also true the other way round.  
E.g., Babel Cards enables to create both sets of cards and single cards. That sounds different, but those items actually behave the same and offer similar features: so, they should look the same.   
* **Brevity**  
Make dialogs short and efficient. Make the interface speak for itself as much as possible.  
E.g., Babel Cards app has different review modes, which names should be as clear as possible to avoid long explanations. 
* **Proximity**  
Get to know the user for an optimized UX. In dialogs, talk directly to them.  
E.g., our app collects data about language learned, use frequency, use styles, preferred review mode...
* **Encouragement**  
Sprinkle encouragement. Always make something happen when the user takes action.  
E.g., our app should encourage the user to learn always more - no matter their current level.         
* **Responsiveness**  
UX should be optimized for all screen sizes and densities.  
E.g., we should provide different layouts and appropriate resources for multiple devices.  
* **Offline mode**  
Prepare a default behaviour for the case when the user is offline, to avoid frustration.  
E.g., for Babel Cards, being online is needed when looking for translations. Be ready for the offline case, too.

### Custom UX guidelines
 
nb: Features : from benchmark + personas (core features + FEATURES SECONDAIRES A REPRENRE + mockups + CAHIER) + UX general detail)     
 

#### 1. Make it fast & easy  
No matter the user profile (see [personas](https://github.com/maudnals/babel-cards/wiki/Personas)), simplicity and speed are critical for Babel Cards app to be used. One should be able to create a card in a couple of seconds, and to review cards quickly on the bus.   
Related concepts: _"Do the heavy lifting for me", "Make important things fast", "Decide for me but let me have the final say", "Show me what I need, when I need it"._  
In our case, respecting this guideline requires **data collection**: see n°8.
  * **<sub>Features impact</sub>**  
<sub>Make card creation effortless, via double spellcheck (word + translation) and default language settings.</sub>  
  * **<sub>UI impact</sub>**  
<sub>Minimize the steps to take one of the 2 core actions, Create and Review (swipe twice + tap once) -> they should be available from the top level.  
Display only few review options to focus on the most useful ones: for example, for the language to display the card in, make it random by default, because it's the most efficient. Make other options (like a timer) available, but via the overflow menu and not on the main screen.  
For review, display sets as a list (more easily readable).</sub>  
  
#### 2. Fire me up  
To help the user achieve their core goal (learn more), several strategies are available and can be combined: challenge them (but smoothly, because some of them didn't necessarily plan to actively review cards), de-bore the learning process, make it satisfying and rewarding.  
Related concepts: _"Make me amazing", "Sprinkle encouragement", "It's not my fault"_    
  * **<sub>Features impact</sub>**  
<sub>Statistics about creation & review.  
Gamified review.  
Challenging notifications: calls to review, stats sumups - but at a frequency that would be lower than his real review pace (no hard push).</sub>  
  * **<sub>UI impact</sub>**  
<sub>Statistics screen should be on a top navigation level.    
Creating cards should be a comforting process. Once a set is created, make it highly visible (on top on all sets + nice sparkle/glow).  
While reviewing cards, special progress bar that sprinkle encouragement and confronts right answers vs false (moe motivating). See wireframes.
After reviewing cards, a screen sums up the results, shows the stats improvement, and suggest other sets to review. If bad results, focus on the rest, and be smooth.  
About stats, they should focus on what the user does well, to encourage them, but also show room for improvement. For example, a user like Pablo would first use the app only to create cards: for him, the stats are mainly about card creation. But below or upon the stats, we place a call to try reviewing.  
And below or upon the stats, a call to start reviewing (via the smart review mode, based on stats ?).  
The stats tab should not be totally empty at the beginning, even though there won't be any stats yet. Same goes for cards: provide the user with a couple of relevant cards sets at the beginning.  
</sub>  

#### 3. Surprise me  
We love surprises: knowing that we'll get something, but not exactly _what_ nor _when_, makes things exciting. Anticipation creates delight.    
  * **<sub>Features impact</sub>**  
<sub>Today's or this week's special(s): quotes, (funny/very typical) expressions, cultural facts. Could be related to the time of the year. E.g. Christmas-related expressions at Christmas time (if it makes sense for this language !), or small facts about national holidays. Several upsides: make todayness matter and give a wider perspective (language is more than just vocabulary).  
Presented on the home screen or as notifications.</sub>  
  * **<sub>UI impact</sub>**  
<sub>Special interactions for review mode selection & card creation (circle spinner inspired from Evernote & Timely) </sub>  
  
#### 4. Back me up  
The app should be reliable, helpful, and give a hand to the user - taht's what makes it really better than pen & paper.     
  * **<sub>Features impact</sub>**  
<sub>Double spellcheck.  
Interface with a translation app.  
Give some hints (the 'flip hint').  
</sub>  
  * **<sub>UI impact</sub>**  
<sub>Reliable means available --> need to be prepared for offline mode.  
**About the hint: it's as a balance between UI and features: it's needed for the user to learn better, but it shouldn't be user-added, because that would make the creation process too heavy. So hint === x 1st letters**</sub>  
 
#### 5. Help me improve  
Babel Cards must help the user learn more efficiently. Requires **data collection**: see n°8.   
  * **<sub>Features impact</sub>**  
<sub>Notifications to stimulate reviewing.  
Optimized review pace.  
Multiple review modes.</sub>  
  * **<sub>UI impact</sub>**  
<sub>Immersive review mode.</sub>  
  
#### 6. (Let me) Make it mine  
Requires **data collection**: see n°8.     
  * **<sub>Features impact</sub>**  
<sub>Notifications = f(timeOfTheYear, reviewFrequency, userHabits)</sub>  
  * **<sub>UI impact</sub>**  
<sub>Custom colors.  
Custom stats.</sub>  
  
#### 7. Make it clean  
Taking quick notes to create single-word cards, alongside with creating sets containing several cards, should result in an 'organized mess'. Users like Marion like their sets to be organized, but users like Pablo don't necessarily feel like sorting things up (see [personas](https://github.com/maudnals/babel-cards/wiki/Personas)).    
  * **<sub>Features impact</sub>**  
<sub>Sets should be searchable, and cards organizable in sets.  
Sets should be taggable with keywords.  
Possible to re-organize cards after creation, i.e. to place them in different sets.</sub>  
  * **<sub>UI impact</sub>**  
<sub>Crisp, crisp UI.</sub>  
  
#### 8. Get to know me  
* Ask the user about their native langage and the language they're learning at the beginning, because it's highely likely that card creation and review will always be about those 2 same languages. That way, setting spellcheck and interfacing with a translation app is easy.  
* Make an relevant enough default setting that would fit most users  
* Watch the user preferences to set them as default  
* Collect usage data for the user's stats, but also to define the notification strategy.   
   
Notes about evolution : 
* 2 tabs: sets and stats  
* 3 tabs: sets - review - stats  
* 3 tabs, new order: sets - stats - review  
So users like Marion will need to scroll once more to get to review, but users like Pablo are more likely to see their stats and get challenged.   

 
Reminders : no. Because the schedule would not be perfect.  
Images : , that's not what we want.  