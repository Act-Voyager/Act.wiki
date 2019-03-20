# Act Requirements Collection

So, we're going to make an attempt to revitalize Act - our Conference Toolkit.  _Again._  At some point we might need to check why the previous attempts dried away, but not today.

Today I (haj) am just asking you to collect requirements.  Just _collect_ them, don't discuss yet.  We have plenty of space to refine and prioritize later.  

But I also have an additional challenge: Please make sure that the requirements do not contain suggestions for solutions.  Include a description of the problem, who has this problem, and why you think this is important.
Just add to the list, feel free to rephrase, reorder and categorize if it is getting too long. After all: This is a Wiki.

There are also a lot of [issues in github](https://github.com/book/Act/issues). And in the medium term we should convert those suggestions to issues on one bug tracker or the other,,

And please also note that there was no decision yet whether we want to update the current ACT code, or start something new from scratch.

  * Non-ASCII characters in the Wiki are garbled.
    * Who has this problem: Readers of the Act Wiki.
    * Why this is important: Many languages have some, and some languages have all their characters outside the ASCII range.  The Wiki is totally useless for the Russian language.
  * I can't figure out how to contribute to Act development.
    * Who has this problem: Software developers who have an idea how to improve Act, and the capability to do it.
    * Why this is important: Act is mainly a volunteers project, in the past sponsor money hasn't covered a commercial development.  For volunteers, priorities are shifting, so it is to be expected with certainty that some volunteers are leaving over time. On the other hand, 65 forks of the repository are a symptom of many people _trying_ to improve and contribute.  There's little flow from these forks into the original repository, though.
  * Act is too difficult to install.  Getting the master branch up and running requires antique versions of Apache and mod_perl.  Installing the PSGI branch is guesswork: the docs don't waste a word on it.
    * Who has this problem: Everyone who tries to run an Act instance, and everyone who wants to test improvements to the production code.
    * Why this is important: Being able to get the stuff up and running is a prerequisite for developing.
    * Related: [GitHub issue 21: Error checking and messages are needed](https:_github.com/book/Act/issues/21), [GitHub issue 1: Port to PSGI/Plack](https:_github.com/book/Act/issues/1), [GitHub issue 49: Merge PSGI](https://github.com/book/Act/issues/49)
  * I'd like to have control over how my personal data is published and shared
    * Who has this problem: Registered users of Act
    * Why this is important: [[https://en.wikipedia.org/wiki/GDPR]] is an EU regulation which "aims primarily to give control to individuals over their personal data".
    * Related: [GitHub Issue 68: Non consent of attendee's data sharing between services and publicly available](https://github.com/book/Act/issues/68)
  * I can't enter a secure GPG Id
    * Who has this problem: Users editing their user profile with a 64-bit GPG key
    * Why this is important: There are many 23 bit public key IDs that have collisions already, see http://evil32.com
    * Related: [GitHub issue 65: "GPG public key ID field only permits weak 32 bit IDs](https://github.com/book/Act/issues/67)
  * I want to log in with my Google account
    * Who has this problem: Users who want to identify themselves
    * Why this is important: Having Yet Another password to remember is annoying
    * Related: [GitHub issue 56: Allow to log in with a Google Account](https://github.com/book/Act/issues/56)
  * I can't remove an unapproved talk from my schedule
    * Who has this problem: Members with talks_admin privilege
    * Why this is important: You can, by mistake, click on the star multiple times, messing up the favourite talks counter.
    * Related: [GitHub issue 43: talks_admin members can add unapproved talks to the personal schedule multiple times](https://github.com/book/Act/issues/43)
  * Annoying: When I attend to several conferences, I need to sign out and sign in each time
    * Who has this problem: Users having registered to more than one conference
    * Why this is important: Not a big issue according to the reporter (maddingue)
    * Related: [GitHub issue 41: allow to be connected to more than one conference](https://github.com/book/Act/issues/41)
  * I can't submit a talk with more than one speaker
    * Who has this problem: Users who want to be speakers
    * Why this is important: Suggested by Rolf Langsdorf (YAPC::EU 2012)
    * Related: [GitHub issue 37: allow more than one speaker per talk](https://github.com/book/Act/issues/37)
  * I can't pay for another person
    * Who has this problem: Act users who want to pay for another attendee
    * Why this is important: According to szabgab, There are many cases when the person who attends the event and the person who actually makes the payment are different.
    * Related: [GitHub issue 34: separate person to arrange payment](https://github.com/book/Act/issues/34)
  * I want to contact other Act users
    * Who has this problem: Act users
    * Why this is important: According to Dolmen, Act should help the participants to communicate between themselves.
    * Related: [GitHub issue 31: List messaging accounts for all registered users](https://github.com/book/Act/issues/31)
  * I want to contact other Act users over Twitter
    * Who has this problem: Act users
    * Why this is important: I have no idea.
    * Related: [GitHub issue 30: Show Twitter account on profile](https://github.com/book/Act/issues/30)
  * I want to add my Twitter username to my profile
    * Who has this problem: Act users
    * Why this is important: ...so that others can contact me.
    * Related: [GitHub issue 29: Twitter username field in profile](https://github.com/book/Act/issues/29)
  * I don't understand the changepwd form
    * Who has this problem: Users who forgot their password
    * Why this is important: Being asked for the current password after you have confessed that you've forgotten it is embarassing.
    * Related: [GitHub issue 25: The changepwd form can be confusing](https://github.com/book/Act/issues/25)
  * The Act user interface is too difficult to customize
    * Who has this problem: Organizers who want to define the UI for their conferences
    * Why this is important: Organizers lack the time, maybe also CSS or TT skills, to adapt the website to the expectations of their attendees and sponsors.
    * Related: [GitHub issue 52: Replace ancient Jquery](https:_github.com/book/Act/issues/52), [GitHub issue 19: Modernize HTML](https:_github.com/book/Act/issues/19)
  * Registration workflow and terminology is confusing
    * Who has this problem: Act users, especially first-time visitors
    * Why this is important: The unclear workflow leads to wrong invoices which can't be corrected within the system.
    * Related: [GitHub issue 18: Registration workflow and terminology is confusing](https://github.com/book/Act/issues/18)
  * Lightning talk speakers must not get free registration
    * Who has this problem: Conference organizers
    * Why this is important: We are on a budget, aren't we?  Submitting a measly Lightning Talk should not be worth so much money.
    * Related: [GitHub issue 17: Create new class of speaker - 'lightning talk speaker'](https://github.com/book/Act/issues/17)
  * I don't want to manually nudge speakers to either confirm or cancel their talks
    * Who has this problem: Conference organizers
    * Why this is important: Knowing which talks are actually being held is necessary for creating the conference schedule and, in case of cancellation, to accept another talk
    * Related: [GitHub issue 15: Cron/Reminder email for unconfirmed talks until speaker confirms](https://github.com/book/Act/issues/15)
  * As a sponsor, I don't want to register all my employees attending the conference separately
    * Who has this problem: Conference sponsors
    * Why this is important: For conference sponsors it isn't convenient to have every attendee to register and purchase her own ticket.  They also want _one_ invoice.  Confirmed with the main sponsor of the German Perl Workshop 2019.
    * Related: [GitHub issue 14: New role for sponsors so they can bulk register / manage users](https://github.com/book/Act/issues/14)
  * Having to creae a bunch of "standard" pages for a conference Wiki is too time consuming
    * Who has this problem: Conference organizers
    * Why this is important: The Wiki is a place for attendees to exchange information.  "Empty" Wikis are not inviting to contribute.
    * Related: [GitHub issue 13: Templates for default wiki pages](https://github.com/book/Act/issues/13)
  * I want to see events on my personal schedule
    * Who has this problem: Conference attendees
    * Why this is important: Attendees need to plan their stay including all the "non-talk" stuff (e.g. registration).
    * Related: [GitHub issue 12: Events should show up on personal schedules](https://github.com/book/Act/issues/12)
  * I want to see what's the next talk in a room
    * Who has this problem: Conference attendees
    * Why this is important: Sometimes there are changes to the schedule which the attendees have on their mobile phones, or they don't have the schedule available otherwise.
    * Related: [GitHub issue 10: Schedule view by room](https://github.com/book/Act/issues/10)
  * Printing the schedule is a mess
    * Who has this problem: Conference attendees preparing their visit
    * Why this is important: According to wolfsage, Each ACT owner likes to create their own layout/CSS, but maybe we should have a standard print CSS that works regardless, and they can edit it if they want? This would allow printing of good schedules
    * Related: [GitHub issue 9: Automatic CSS for printing of schedules](https://github.com/book/Act/issues/9)
  * These badges are unreadable from more than 20cm distance!
    * Who has this problem: Attendees trying to figure out the name of the person they're talking to
    * Why this is important: Persons and their names are important.  The location and year aren't: Attendees can figure out where they are without consulting each others' badge.
    * Related: [GitHub issue 7: Badge template + printing](https://github.com/book/Act/issues/7)
  * I want to nudge all attendees who haven't paid in one go
    * Who has this problem: Conference organizers
    * Why this is important: Organizers are short on time before the conference.  Act could support them with "standard" tasks.
    * Related: [GitHub issue 6: Bulk email and templates](https://github.com/book/Act/issues/6)
  * I want to be informed about new accepted talks
    * Who has this problem: People who are unsure whether the conference is worth it, or who need to convince their bosses or sponsors
    * Why this is important: The readiness to spend money for traveling, hotel, or sponsoring might depend on whether the conference offers talks which are relevant to one's targets.
    * Related: [GitHub issue 5: Accepted Talks feed](https://github.com/book/Act/issues/5)
  * The receipt that is auto-generated out of Act is not acceptable.
    * Who has this problem: Conference attendees who need to provide the receipt to their employer or similar
    * Why this is important: Being unable to get refunding for a conference ticket because the receipt doesn't fulfil the requirements is frustrating.
    * Related: [GitHub issue 4: Receipt Templates/Fixes](https://github.com/book/Act/issues/4)

## GitHub issues not included (yet)
  * [GitHub issue 67: "Other Act conferences" links sometimes 404](https://github.com/book/Act/issues/67)
  * [GitHub issue 46: personal schedule star/unstar count handling is incorrect on multi-session talks](https://github.com/book/Act/issues/46)
  * [GitHub issue 44: HTML title of a news entry should be the news title (not only "News")](https://github.com/book/Act/issues/44)
  * [GitHub issue 40: support generic key/value fields](https://github.com/book/Act/issues/40)
  * [GitHub issue 39: please notify a range of sites/online calendars of events](https://github.com/book/Act/issues/39)
  * [GitHub issue 38: display rooms even when no talk is scheduled](https://github.com/book/Act/issues/38)
  * [GitHub issue 36: include a "allow video recording" checkbox at talk submission/edition](https://github.com/book/Act/issues/36) - maybe implemented, no tests, maybe broken
  * [GitHub issue 35: include the talk title in the content of the page](https://github.com/book/Act/issues/35) - implemented, no tests
  * [GitHub issue 28:Missing number in /stats](https://github.com/book/Act/issues/28) - looks like a bug
  * [GitHub issue 22: CSS resources don't transfer correctly in PSGI branch](https://github.com/book/Act/issues/22) - fixed, or isn't it?
  * [GitHub issue 20: All conference config should be editable from the web](https://github.com/book/Act/issues/20) - done, via github push
  * [GitHub issue 16: Real talk descriptions vs teaser descriptions](https://github.com/book/Act/issues/16) - implemented, or isn't it?
  * [GitHub issue 11: BOFs should be treated like talks](https://github.com/book/Act/issues/11) - where's the problem?
  * [GitHub issue 8: Support for Facebook Connect](https://github.com/book/Act/issues/8) - whatever this might be
  * [GitHub issue 3: Update the Wiki Toolkit to be more Robust/extensive](https://github.com/book/Act/issues/3)
  * [GitHub issue 2: Create events that are not tied to rooms](https://github.com/book/Act/issues/2) - solved, or isn't it?
