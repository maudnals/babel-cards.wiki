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
* Images : would make the creation process too heavy, that's not what we want.  
Exampe of the hint as a balance btw ux and features
  * **Surprise**  
We do like surprises: knowing that we'll get something, but no knowing exactly what, makes things exciting. Anticipation creates delight.  
E.g., our app should provide the user with some unexpected gifts.

#### 1. Make it fast & easy  
  * **<sub>Feature Consequence</sub>**  
<sub>Make card creation effortless: via spellcheck and default language settings (ask for the preferred language at the beginning, because it's highely likely that card creation will always be about the 2 same languages) = _"Get to know me", "Do the heavy lifting for me"_</sub>  
  * **<sub>UI Consequence</sub>**  
<sub>Minimum number of steps to take one of the 2 core actions, Create and Review (swipe twice + tap once) -> available from the top level, in the main screen for create. (one may be in a hurry situation when taking a note) = "Make important things fast". Display only few review options to focus on the most useful ones (eg: for the language to display the card in, make it random by default select random, because it's the most efficient when reviewing cards). Make other options (like a timer) available, but via the overflow menu and not on the main screen. Its means making an relevant enough default setting, and watching the user preferences to set the default to it. = "Decide for me but let me have the final say" , "Show me what I need, when I need it". Review tab: as a list (+ easily readable) + radio buttons (to avoid 3 play buttons)</sub>  
  
#### 2. Fire me up    
  * **<sub>Feature Consequence</sub>**  
<sub></sub>  
  * **<sub>UI Consequence</sub>**  
<sub></sub>  

#### 3. Surprise me    
  * **<sub>Feature Consequence</sub>**  
<sub></sub>  
  * **<sub>UI Consequence</sub>**  
<sub></sub>  
  
#### 4. Back me up    
  * **<sub>Feature Consequence</sub>**  
<sub></sub>  
  * **<sub>UI Consequence</sub>**  
<sub></sub>  
  
#### 5. Help me improve    
  * **<sub>Feature Consequence</sub>**  
<sub></sub>  
  * **<sub>UI Consequence</sub>**  
<sub></sub>  
  
#### 6. (Let me) Make it mine    
  * **<sub>Feature Consequence</sub>**  
<sub></sub>  
  * **<sub>UI Consequence</sub>**  
<sub></sub>  
  
#### 7. Make it clean    
  * **<sub>Feature Consequence</sub>**  
<sub>Sortable, organizable. Can re-organize cards after creation.</sub>  
  * **<sub>UI Consequence</sub>**  
<sub></sub>    
  
2. Fire me up
Challenge me - but smoothly ! 
Make me amazing/Engage me. 
Not boring, bu fun. 
3. Surprise me  
Ex: quote of the day. 
4. Back me up  
(available, helpful: from the personas + related to the make me amazing)  
5. Help me improve  
-> efficicency 
UX to features


| UX idea        | Feature Consequence           |
| ------------- | ------------- |
| Make it fast & easy | Make card creation effortless: via spellcheck and default language settings (ask for the preferred language at the beginning, because it's highely likely that card creation will always be about the 2 same languages) = _"Get to know me", "Do the heavy lifting for me"_ |
| Challenge me - but smoothly !     | Statistics screen. Challenging notifications - but at a frequency lower than his real review pace. Reminders : no. Because the schedule would not be perfect. Better use some accurate notifications (pertinentes) based on what has been reviewed. Provide the user with a couple of sets at the beginning |
| Make me amazing/Engage me | Provide the user with a couple of sets at the beginning. give some 'hints' (the flip hint). The user could never review his cards, and use the app only to create cards. In this case, the stats are all about card creation. And below or upon the stats, a call to start reviewing (via the smart review mode, based on stats ?).  |
| Surprise me | Quote or of the day/Expression/today's special(s) (/funny expression / cultural fact)(2 upsides : make todayness matter and give a cultural/more exciting and concrete perspective)
notifications. f(timeOfTheYear). the stats tab should not be totally empty at the beginning, even though there won't be no stats yet. Same goes for cards. |
| Back me up     | hints ('the flip hint'), spellcheck, give some 'hints' (the flip hint) | 
| Help me improve|  Notifications. Optimize review pace. We need to know him, so ask him at the beginning, and also collect data !! |
| (Let me) Make it mine     | Notification=f(timeOfTheYear, reviewFrequency)  | 
| Make it clean     | Sortable cards |

 
UX to UI

| UX idea        | UI Consequence           |
| ------------- |-------------|
| Make it fast & easy | Minimum number of steps to take one of the 2 core actions, Create and Review (swipe twice + tap once) -> available from the top level, in the main screen for create. (one may be in a hurry situation when taking a note) = _"Make important things fast"_. Display only few review options to focus on the most useful ones (eg: for the language to display the card in, make it random by default select random, because it's the most efficient when reviewing cards). Make other options (like a timer) available, but via the overflow menu and not on the main screen. Its means making an relevant enough default setting, and watching the user preferences to set the default to it. = _"Decide for me but let me have the final say"_ , "_Show me what I need, when I need it_". Review tab: as a list (+ easily readable) + radio buttons (to avoid 3 play buttons)        |
| Challenge me - but smoothly !     | Statistics screen should be on a top navigation level>. Special progress bar during cards review (-> wireframes). notify. |
| Make me amazing/Engage me | Sprinkle encouragement on the progress bar. Circle spinner: from Timely, Evernote. Notify; rEWARD ME WITH stats after it. UI hint (cool, smooth). the user should feel that he's doing well while creating his cards (comforting process). The user could never review his cards, and use the app only to create cards. In this case, the stats are all about card creation. And below or upon the stats, a call to start reviewing (via the smart review mode, based on stats ?).   |
| Surprise me | the stats tab should not be totally empty at the beginning, even though there won't be no stats yet. Same goes for cards. |
| Back me up     |  give some 'hints' (the flip hint)| 
| Help me improve|  Immersive review mode. Say it's optimized.|
| (Let me) Make it mine     | custom color   | 
| Make it clean/sortable     |  |  

Notes about evolution : 
* 2 tabs: sets and stats  
* 3 tabs: sets and review and stats  
* 3 tabs, new order: sets - stats - review  
* 3 tabs Déplacer l’onglet stats au mileu ? Oui car review smar possible ! Et comme ça Pablo qui est un peu challenge jettera peut-être un oeil à ses stats ! So users like Marion will need to scroll once more to get to rview, but users lik Pablo are more likely to see the stats and get challenged.