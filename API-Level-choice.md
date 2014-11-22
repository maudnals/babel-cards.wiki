## Core feature & core criteria  

One core idea is to enable the user to create its own cards. This should be:  
* Effortless - easier than paper/pen, because no need to check the spelling via an external resource    
* Fast - faster than paper/pen   
* Rewarding - the user shouldn't get the feeling that he's making mistakes when creating cards.  

=> **Spellchecking and correction are critical for te app to be used.**  

We want:    
* Spellchecking in the language(s) that the user is learning -> need for 3rd party dictionaries  
* Easy correction.  
  
## Spellchecking in API 14+  

**Extract: Improved text input and spell-checking from Android 4.0**    
Source: [Android 4 Highlighs (API 14+)](https://developer.android.com/about/versions/android-4.0-highlights.html)

"_The soft keyboard in Android 4.0 makes text input even faster and more accurate. Error correction and word suggestion are improved through a new set of default dictionaries and more accurate heuristics for handling cases such as double-typed characters, skipped letters, and omitted spaces. Word suggestion is also improved and the suggestion strip is simplified to show only three words at a time._

_To fix misspelled words more easily, Android 4.0 adds a spell-checker that locates and underlines errors and suggests replacement words. With one tap, users can choose from multiple spelling suggestions, delete a word, or add it to the dictionary. Users can even tap to see replacement suggestions for words that are spelled correctly. For specialized features or additional languages, users can now download and install third-party dictionaries, spell-checkers, and other text services._"  
  
  
That's what we want !  
  

## API use  

Fixing the min API level at 14 (ICE_CREAM_SANDWICH) would bring those nice spell-checking features ([SpellChecker*](http://developer.android.com/guide/topics/text/spell-checker-framework.html) classes).
  
How many users would be lost ?  

**API Use Chart (2014.11)**    
Source: [Android Dashboards](https://developer.android.com/about/dashboards/index.html)  
  
![](images/Android API chart.PNG)  

Gingerbread + Froyo = 10.4% of Android devices in November of 2014. Looks like acceptable, given also that Android 5.0 has just been released and may spread fast, replacing older API levels as users replace their phones.




