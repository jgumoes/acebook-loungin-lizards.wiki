Today we started the second sprint! (25/03/21 - 26/03/21)
# Day 1 (25/03/21)

## Daily Stand-Up
```
Discussed what's going well so far, and the benefits and drawbacks of using Rails.
```
An advantage of using it is that it's quick to get an entire framework set up from scratch, but understanding how it does that can be overwhelming. Adding gems like Devise also adds to this confusion because they do so much under the hood, which is super helpful but very confusing when you have no idea what's happening. 

It seems that the reason for this is that Rails prioritises convention over configuration, which means that it's very strict about how things _should_ be done. This can be help you get lots of stuff done super quickly, but can also be frustrating when you want to experiment or learn in other ways. Because we're learning the conventions right now but don't know them well, it can feel quite restrictive at times - especially compared to other frameworks like Sinatra which are a lot more straightforward but also relatively less powerful.
```
We decided to carry on working on the user stories from yesterday afternoon.
We decided to rotate teams in the afternoon.
```
## Retro

**What went well**
```
Feel like we've made good progress with the user stories!
Got actual tests written wooo
Slowly but surely getting a more solid grasp on Rails fundamentals
Jack used his sick Regex skills to fix Devise's broken email validation
```
**Features**
```
**Implemented**

Users can only update their own posts
Users see a helpful message when trying to update other people's posts
Users can delete posts
Users are redirected to a sign up/sign in page if they're not logged in - they cannot access posts
Github log-in infrastructure built

**Still to do**

Users get a message if they try to delete other users’ posts
Un-skip controller specs and get them passing
Complete Github log-in/fix errors
```

**Things to improve**
```
Adam: Understand Rails faster, wants to know more about how stuff works (everyone agrees)
Jai: Get confident with testing in Rails, and more confident with it in general
```

**Plan for tomorrow**
```
 Morning
----------
- 10 am: Daily Stand-Up
- Finish up tests and features on current user stories (Max 50 minutes)
- Add some basic styling (look into Bulma, or another library)
- Client Review before lunch

 Afternoon
-----------
- 2pm: Team meeting to decide on next direction
- Fix CD issues
- Week 1 Retro
```
