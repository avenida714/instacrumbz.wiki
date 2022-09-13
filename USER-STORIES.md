# User Stories

# Users

Sign up - As a new visitor to the site, users can create an account using our sign-up form. Signed out users will only be able to view the welcome/splash page. 

Demo - A demo user will be available for those who do not wish to go through the registration process. Signing in with the Demo will allow visitors to use the full function of the site as if they were logged in. 

Login In - Users with an account will be able to log in.

Log Out - Users who are logged in can log out and be directed to the splash page. 

## Acceptance Criteria
Page should be attractive
Page should clearly show buttons on the page for each
Log in, Demo, and signup buttons should be easily accessible


# Images (full)
Logged in users, including the Demo user, can clearly see a button that allows them to create an image post.
This button will show them a form to input all information needed: image url (or aws later), and a description. A submit button will successfully create the image post once all fields are filled out properly; validations will ensure that data is legitimate, and an error warning will be displayed when it is not.

Logged in users can also view image posts, comment on posts, and like posts from other users. Users who are not logged in will be unable to engage with posts in this way. 

Logged in users will be able to edit the details of only those posts they have created.

Logged in users will be able to delete image posts that only they have created. 

## Acceptance Criteria:
A gallery of posts will display beautifully on a logged in user's feed.
Users can click on a post in order to see it’s information: a larger image, the description, likes, and comments.
The profile page of each user will catalog all of their image posts. 
Logged in users can comment on and/or like posts.
Logged out users will be redirected to log in; they will not be allowed to like or comment.
Edit and delete functions will only be enabled if the user is the owner/creator of the image post.



# Commenting on Images (full)
Logged in users, including the Demo user, can clearly see a comment field that allows them to comment on an image post.
A post button will activate when a comment field is no longer empty. This button will successfully allow users to post comments.

Logged in users can read comments posted by themselves and other users. 

## Acceptance Criteria:
    All image posts will have an accompanying text field where comments can be made.
    A post button will become active only when a logged in user has input text.
    The post button will submit the text field and the user will see their comment.
    Comments can be deleted if the user is the owner of the comment.
Comments can be read by anyone, logged in or out.
An update button will be visible to only those who own the comment. When pressed, users will be allowed to change the text of their comment and resubmit it.



# Likes 
Logged in users, including the Demo user, can like image posts by clicking on a like icon. Users can click the same icon to effectively ‘unlike’ the post, removing the like. Users can only unlike posts of their own likes. All image posts will show a tally of their likes. This tally will increment by one when a user likes a post; it will decrement by one when the same user decides to unlike a post. 
Users can only like a post one time.

## Acceptance Criteria:
    Likes will only be functional when a user is logged in.
    Image posts will maintain a dynamic tally of their likes.
    A user cannot like a post more than once.

# Following and photo feed
All logged in users will have a photo feed which will be populated by image posts from users they follow.
Logged in users, including the Demo user, can follow other users by clicking a follow icon.
Users will be able to unfollow a user by clicking the same icon.
Users will keep a tally of other users who follow them.

## Acceptance Criteria: 
    Following can only be done by a logged in user.
    User profiles will keep a tally of other users who follow them.
    A user’s feed will be populated by posts from other users they follow. 
