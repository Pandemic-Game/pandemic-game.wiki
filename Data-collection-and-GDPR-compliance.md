Data collection motto: "Just because we can, doesn't mean we should."

GDPR (General Data Protection Regulation - EU) defines personal data as: "any information relating to an identified or identifiable natural person (‘data subject’); an identifiable natural person is one who can be identified, directly or indirectly, in particular by reference to an identifier such as a name, an identification number, location data, an online identifier or to one or more factors specific to the physical, physiological, genetic, mental, economic, cultural or social identity of that natural person" (Article 4(1)). 
- To be on the safe side, we should treat all information we collect as personal data. 
- We should not make claims that we are not 100% sure about. For example, we shouldn't claim we anonymize data as most likely all we do is pseudonymisation. 

Below I describe what we need to do for different types of users:
1. User A "First time in the game"
Before we collect any data from this user, the user is prompted with a form that ask consent for data collection. The default option is "NO". The user needs to opt-in for any type of data collection.

2. User B "returning user on the same device"
If the user has previously declined data collection, then we won't be able to know they are returning. If this user has previously agreed to data collection, we might be able to tell that they are a returning user. If the game has a login/create account functionality, then user B can login and get access to game history.

3. User C "returning user on a new / different device"
The user sees the same first screen as user A because they are on a new device. If the game has a login functionality, then user C can login and then we'll know they are returning.

What data we could collect (with consent):
- unique_id (this could identify: device (this means recognizing returning devices), session (this way we don't care about returning devices), user (if they create an account))
- location (doesn't have to be too precise, city or county level should be enough)
- local time (good to know what time of the day users are more likely to play)
- device information:
    - screen size and resolution
- timestamped actions in the game:
    - clicks: what they clicked on
- timestamped changes in the information on display. For example: the number of positive cases shown on the screen at time t (even more so if this is a random draw). We need to know what information was available on the screen at the same time when the user took a specific action (click).
- for users who create a profile:
    - email address
    - we could ask for a bit more info, though I'm not sure if we can argue that we need this information to provide them with the service (access to the game).
- for users who agree to data collection but do not create a profile: we collect data that describes the user's actions and game information. We won't use surveys or other more standard types of questionnaires. 

Where do we store data?
- Ideally, data is stored within the EU.
- We need to have clear agreements on who can process what data. Also to prevent data loss :) 

This is a good example of a consent form: https://www.surfspot.nl/ Why:
- the cookie button remains accessible even after the user made a choice. So it is easy for the user to change things later on. According to the GDPR, it should be as easy to revoke consent as it was to give it. Most websites don't follow this rule - as soon as you've make your cookie choices, that form is forever gone so the only way to change smth is to delete cookies and revisit the webpage.
- they don't have use many cookies so it's possible that the user understands what they are consenting to
- easy to access the cookie statement. We'll need to have a privacy statement where we describe what data we collect and how we use it. 
