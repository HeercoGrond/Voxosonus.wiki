![Voxosonus Logo](https://raw.githubusercontent.com/HeercoGrond/Voxosonus/master/WikiImages/Voxosonus_Full.png)

Welcome to Voxosonus Wiki - It will for now only hold one page namely the one describing the public functions in the Voxosonus class that can be implemented when you load the Voxosonus framework and their intent.

# Functions, Variables and Protocols

## Variables

### delegate
In order to implement the VoxosonusDelegate protocol a class must become a delegate of this. Assign the delegate once you've made a reference for the Voxosonus class.
`public weak var delegate: VoxosonusDelegate!`

**Usage**

```
var model = Voxosonus()
model.delegate = self
```

## Functions

### listenFor

Subscribes a tag or multiple tags to the LanguageAnalyzer and activates speech recognition.
    
**Usage** 
```
var model = Voxosonus()

model.listenFor(tag: "decision_replies")
//or
model.listenFor(tags: ["decision_replies", "acknowledgement"])
```  

### subscribeTag

Subscribes a tag or multiple tags to the LanguageAnalyzer
```
var model = Voxosonus()

model.subscribeTag(tag: "decision_replies")
//or
model.subscribeTags(tags: ["decision_replies", "acknowledgement"])
```

### removeTag

Removes a tag or multiple tags from the LanguageAnalyzer
```
var model = Voxosonus()

model.removeTag(tag: "decision_replies")
//or
model.removeTags(tags: ["decision_replies", "acknowledgement"])
``` 

### isReady

Returns a boolean.
Verifies whether or not the SpeechRecognizer is ready to activate.  

**Usage**
```
var model = Voxosonus()
print(model.isReady()) // "True" or "False" 
```

### isReady

Change the language identifier used for the SpeechRecognizer. The default is "en-US". 

**Usage**
```
var model = Voxosonus()
model.changeIdentifier(identifier: "en-GB")
``` 

### setListenTime

Change the length of time the SpeechRecognizer will listen for input from speech in seconds. The default is 4 seconds.

**Usage**
```
var model = Voxosonus()
model.setListenTime(deadlineTimer: 10)
``` 

### analyze

Analyze existing sentence, in case voice recognition is not needed. Make sure you have subscribed tags or this will simply not output anything since it'll have no tags to compare to.

**Usage**
```
class SomeClass: VoxosonusDelegate {  
    override func init() { 
        var model = Voxosonus()
        model.delegate = self
        model.analyze("Yes, this is an acknowledgement sentence!")
    }

    func labelFound(label: String){
        print(label) //"decision_replies"
    }
}
```       
### startListening

Start speech recognition.

**Usage**
```
var model = Voxosonus()
model.startListening()
```   

### cleanTags

Clean all subscribed tags in the LanguageAnalyzer.

**Usage**
```
var model = Voxosonus()
model.cleanTags()
```     

## Protocols

### VoxosonusDelegate

Protocol impementing the labelFound function for use in your application once the loop has been completed. Returns a string based label.

**Usage**
```
class SomeClass: VoxosonusDelegate {  
    override func init() { 
        var model = Voxosonus()
        model.delegate = self
        model.analyze("Yes, this is an acknowledgement sentence!")
    }

    func labelFound(label: String){
        print(label) //"decision_replies"
    }
}
```