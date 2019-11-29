# Mood Tracker
A social network where users can post their moods.

# People
### User
Any person that has created a profile with a unique user id.
### Follower
A user that follows another user and can view their mood. The user
must accept a follow request from the follower beforehand.
### Participant
Also a user of the app but seen from the perspective of the user.

# User Profile
### User id
A special set of characters that is used to identify the user.
### Password
A set of characters used to access the account. The minimum length should be 8.
### User Email
This is hidden so that only the user may view it. The user may use this in the event
that they forget their user id or password.
### Posts
The total number of posts the user has made that has been saved by the app and have not been deleted by the user.
### Followers
Displays the total number of followers at the time. This feature can be made private by the user.
### Following
Shows the total number of people you are following. This feature can be made private by the user.
### Profile Picture
An image that is set to a default thumbnail that the user can change to whatever they like.
### Mood History List
A list of all of the posts that the user has made, sorted from newest to oldest.

# Performable Actions
### Login
A user can log in to the app using a user id and a password
### Register
A user can create an account with a user id and a password
### Create Mood Event
A user can make an unlimited number of posts at one point in time regarding their mood, social state, etc.
A mood event without the required fields or an event that hasn't been posted will not be saved.
### Edit Mood Event
A user can edit the information on their previous mood events, as well as delete them.
### Accept/Decline Follow Requests
A user can choose to accept or decline the follow requests of other participants.
### Send Follow Requests
A user can also send a follow request to another participant. They are not allowed to view the mood history of
other users until they have accepted their follow request.
### View Followers
A user can view a list of users that are following them
### View Following
A user can also view all the participants who have accepted their follow requests
### Find User
A user can find participants using their user id

# Views
### Login View
A view that shows up when the app detects that the user is logged out. It asks the
user to input their unique user id and password in order to login. You can also switch
to the register screen if the user does not have an account yet. You can also request
your user id and password to be emailed to you in case you forget.
### Registration View
A view that asks you to input a unique user id, password, and email address.
### Forgot Id/Password
A view that asks the user to input their email address so that they can have their
user id and password emailed to them.
### Create Mood Event View
Allows the user to input the details of a mood event that they can choose to post
### Home View
Shows the user a list of mood posts made by the participants he/she is following.
### Profile
Shows the user his/her own profile, as well all the user's posts
### Map View
Shows the map API with pins to mark the location of each of the user's mood events that have a
location attached. The user can also switch to view a map showing only the followers.

# The Mood
### Mood Event
A post created by a user that contains the following details
* emoji (indicates the user's mood at the time)
* reason (optional) (a three-word description)
* social state (optional) (can be (1) alone, (2) with one person, (3) with two or more people, or (4) with a crowd)
* picture (optional) (an image that can be used as a reason by the user to express the reason for their mood)
### Mood History
A list of posts created by the user, sorted from newest to oldest. This list is only available to view for the user and their followers.

# MIT License
Copyright (c) 2019 CMPUT301F19T31

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

# References
Code design influenced with Snapchat and Instagram