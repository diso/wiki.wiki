## Current work
Martin Atkins and Dave Recordon have two draft specs available:

* Activities in Atom
* Activity Schema

This work is being discussed on the mailing list.

## Components
Three specific components were identified at IIW2008b which will need to be addressed:
* **schema** - most activity metadata can be expressed in existing feed formats (RSS and Atom).  We need to define a common schema for expressing those additional pieces which are missing.
* **data flow** - How is the data transmitted from the producer to the consumer?  Push, pull, "tickler" (ala gnip)?
* **connection initiation** - a user should be able to initiate the connection from the producer to the consumer from either end.  This will likely require some kind of advertised "registration service" implemented by one or both parties

Additionally, activity aggregators will likely need to address:

* **duplicate activities** - as a activities are consumed and re-published or published from multiple sources (think ping.fm), aggregators will likely want to remove these duplicates
* **related activities** - if an activity is in response to another activity, or is otherwise related, need this be expressed?
* **grouped activities** - if multiple actors performed the same activity on the same object, or if one actor performed an activity on multiple objects (eg. uploaded multiple photos), it may be desirable to group these activities together

## Events
* 2009-01-08-activity-streams-meetup
* 2008-10-21-activity-streams-meetup
* 2008-09-22-activity-streams-meetup
* iiw2008b-session

## Presentations
* [Activity Streams](http://www.slideshare.net/factoryjoe/activity-streams-973210) presented at Facebook in Jan '09 by Chris Messina.
* [Activity Streams](http://www.slideshare.net/factoryjoe/activity-streams-presentation) presented at the Learn about the Open Stack meetup in Dec '08 by Chris Messina.

## See Also
* activity-streams-verbs 
* activity-streams-objects
* activity-streams-examples
* Other kinds of Actions
* http://microformats.org/wiki/activity-streams
* http://microformats.org/wiki/activity-verb-examples
* http://microformats.org/wiki/activity-verb-brainstorming
* future homepage of this effort