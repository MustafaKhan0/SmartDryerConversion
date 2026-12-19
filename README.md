# Smart Dryer Conversion
Adding mobile notifications to an old-school dryer




## Process

### Project Requirements and Constraints:
- Detect when the dryer is done (by some means)
- Notification
    - Send to a smart phone
    - OR play a somewhat loud notification sound in the top level of my home
- Ideally use either hardware I already have or inexpensive
    - I have an old chromebook, a couple old laptops, few old iPhones
    - ESP32 + basic sensors
- I do have decent wifi in my basement (not great, but should be good enough)


### Final(ish) Idea Proposal:
- Create a web app (static HTML+CSS+JS on GitHub Pages), which uses microphone to detect the dryer finishing (the chime it plays at the end).
- Website will run on old iPhone by using "kiosk mode", really just guided access, and disabling auto lock. 
- Need to figure out detection mechanism - I don't know that much, so I'm going to research it. 

**Research**:
- ML
    - RNN
    - CNN
    - Basic NN
- Non ML
    - Tone detection + timing
    - Spectrogram template matching
    - Matched filter (raw waveform cross-corelation)
    - Audio fingerprinting
    - Mel-Frequency Cepstral Coefficients + dynamic time warping


### Plan / Todo:
- [ ] Data
    - [ ] Collect audio samples of dryer chime
        - Different angles, different positioning
    - [ ] Collect audio samples of ambient noise
        - Dryer running, washer running, person walking
        - Using the sink, dehumidifier, talking, etc
- [ ] Evaluation
- [ ] Research
- [ ] Brainstorming
    - [ ] Should I detect when the dryer starts, to be able to create a state machine (i.e. only detect dryer stop when the dryer is running, not 24/7)?





### Idea 1:
* Using an ESP32, read the timer / chime signal from the washing machine itself.
* ESP32 sends notification via ntfy.sh to phone

Pros: Very reliable - almost guaranteed (nothing is guaranteed) that the dryer finishing will be detected. Simple notification system. Relatively cheap hardware (though I just don't have an ESP32 with me rn). 
Cons: This dryer is actually still under warranty, so I don't want to void it. Also more hardware integration and reverse-engineering required. 



### Idea 2:
- Use iPhone built in appliance recognition to detect the dryer ending.
- Use Apple Shortcuts / Automation to send notification via ntfy.

Disclosure: That was all claude

Pros: Simple, easy to implement.
Cons: Hardware financially expensive, but not economically expensive (I'm not planning to sell any old phones, and it isn't going to get used anyways). Also, I tried sound recognition, and it didn't work on my iPhone SE Gen 1.


### Idea 3:
- Use a smart plug to detect current draw decrease.


Pros: More consistent / reliable. No complex hardware requirements
Cons: Adds a smart plug in front of the dryer, which (though it is gas) has decent current requirements, which I would not want to risk compromising or damaging. 


### Idea 4: 
- Create an app that uses sound recognition of some kind, to detect the dryer chime.
- Send notification via ntfy.sh
- Run on old iPhone

I thought this might have to be an actual app on iOS (which requires the Apple Dev Membership I don't have), but setting permissions right + using "kiosk mode" through guided access in accessiblities + disable auto-lock, will allow me to use a website. 




### Other general ideas
- Use LoRA or local websocket server to send a notification to a base station on the upper level, play an audible notification
    - More hardware complexity (need not just one hardware device but 2), more software complexity, and more cost - ntfy.sh will work for this use case.

