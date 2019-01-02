![Voxosonus Logo](https://raw.githubusercontent.com/HeercoGrond/Voxosonus/master/WikiImages/Voxosonus_Full.png)

Welcome to Voxosonus Wiki - It will for now only hold one page namely the one describing the public functions in the Voxosonus class that can be implemented when you load the Voxosonus framework and their intent.

# Classes, Variables, Functions and Protocols

## Classes

### Tag

Voxosonus makes use of a 'Tag' class to subscribe and return the retrieved prediction. This is done so developers can extend this class should they need it.

**Usage**
```Swift
var tag = Tag(tagname: "decision_replies")
print(tag.value); // "decisions_replies"
model.subscribeTag(tag: tag);
```

## Variables

### delegate
In order to implement the VoxosonusDelegate protocol a class must become a delegate of this. Assign the delegate once you've made a reference for the Voxosonus class.
`public weak var delegate: VoxosonusDelegate!`

**Usage**

```Swift
var model = Voxosonus()
model.delegate = self
```

## Functions

### listenFor

Subscribes a tag or multiple tags to the LanguageAnalyzer and activates speech recognition.
    
**Usage** 
```Swift
var model = Voxosonus()

model.listenFor(tag: Tag(tagname: "decision_replies"))
//or
model.listenFor(tags: [Tag(tagname: "decision_replies"), Tag(tagname: "acknowledgement")])
```  

### subscribeTag

Subscribes a tag or multiple tags to the LanguageAnalyzer
```Swift
var model = Voxosonus()

model.subscribeTag(tag: Tag(tagname: "decision_replies"))
//or
model.subscribeTags(tags: [Tag(tagname: "decision_replies"), Tag(tagname: "acknowledgement")])
```

### removeTag

Removes a tag or multiple tags from the LanguageAnalyzer
```Swift
var model = Voxosonus()

model.removeTag(tag: Tag(tagname: "decisions_replies")
//or
model.removeTags(tags: [Tag(tagname: "decision_replies"), Tag(tagname: "acknowledgement")])
``` 

### isReady

Verifies whether or not the SpeechRecognizer is ready to activate.  

**Usage**
```Swift
var model = Voxosonus()
print(model.isReady()) // "True" or "False" 
```

### changeIdentifier

Change the language identifier used for the SpeechRecognizer. The default is "en-US". 

**Usage**
```Swift
var model = Voxosonus()
model.changeIdentifier(identifier: "en-GB")
``` 

### setListenTime

Change the length of time the SpeechRecognizer will listen for input from speech in seconds. The default is 4 seconds.

**Usage**
```Swift
var model = Voxosonus()
model.setListenTime(deadlineTimer: 10)
``` 

### analyze

Analyze existing sentence, in case voice recognition is not needed. Make sure you have subscribed tags or this will simply not output anything since it'll have no tags to compare to.

**Usage**
```Swift
class SomeClass: VoxosonusDelegate {  
    override func init() { 
        var model = Voxosonus()
        model.delegate = self
        model.subscribeTag(tag: Tag("decision_replies"))
        model.analyze("Yes, this is an acknowledgement sentence!")
    }

    func labelFound(label: Tag){
        print(label.value) //"decision_replies"
    }
}
```       
### startListening

Start speech recognition.

**Usage**
```Swift
var model = Voxosonus()
model.startListening()
```   

### cleanTags

Clean all subscribed tags in the LanguageAnalyzer.

**Usage**
```Swift
var model = Voxosonus()
model.cleanTags()
```     

## Protocols

### VoxosonusDelegate

Protocol impementing the labelFound function for use in your application once the loop has been completed. Returns a string based label.

**Usage**
```Swift
class SomeClass: VoxosonusDelegate {  
    override func init() { 
        var model = Voxosonus()
        model.delegate = self
        model.subscribeTag(tag: Tag("decision_replies"))
        model.analyze("Yes, this is an acknowledgement sentence!")
    }

    func labelFound(label: Tag){
        print(label.value) //"decision_replies"
    }
}
```