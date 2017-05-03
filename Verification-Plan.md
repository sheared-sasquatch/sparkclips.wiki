# Verification plan - SparkClips

### General requirements
* Users must be able to sign up and create a profile
  * Verification: We will manually create test user accounts to confirm account creation as well as test repeated login/logout functionality. 
	

### Style Gallery
* Users, upon entering the Style Gallery, shall see a default set of hairstyles based on the amount of ‘likes/favorites’ the record has sorted in descending order. 
  * Verification: We will manually test the Style Gallery page with records containing varying amount of ‘likes’ to confirm page loads as depicted above. 
	
  * Each page should display 8 styles with paginations (pagination: allow to page through results). 
  * Users must be able to flip through the paginations. 
  
  * Verification: Manual testing of an instance of the webpage on a standard mobile browser view. Checking for each of the above features.

* Users must be able to filter out styles based on a set of defined characteristics. 
  * Characteristics must at least include the following:
    * Hair Length (Long, Short)
    * Hair Quality (Curly, Straight, Fuzzy)
    * Daily Maintenance Effort (High, Low, None)
    * Facial Hair (Yes, No)
    * Time to next Barber visit (range from 1 week to 4 weeks)
  * Should a user like to filter results, they may change the filter field(s) and on click of an “Update” button, the results will be updated accordingly by reloading the page.
  * Verification: We will be loading webpage and trying each filter option individually, and checking to see that results, once submitted, are loaded and only applicable for the given filter. Then combinations of all available filters should be tried.
* Users must be able to bookmark/un-bookmark (“star”) styles. 
  * Each style will have an accompanied “star” ☆. 
  * An empty star ☆ indicates an un-bookmarked style
  * A filled star ★ indicates a bookmarked style. 
  * On each click of the star changes whether or not a style is bookmarked. 
  * These stars are tallied to present a criteria for loading most relevant styles
  * Verification: Styles should be favored on a blank instance and then the webpage reloaded to see if they become the most relevant in a non-filtered view of the gallery. Then viewing  the “favorites tab” after favoriting should cause the favored hairstyle card to appear there.

### Hair cut log (the “Hairy diary”)
* Users must be able to create a haircut record
  * Users must be able to upload images to their haircut log
    * Verification: We will write unit tests that test the dependents of the “Blob Bob” component to verify that the upload image logic is correct
  * Users should be able to record and view the details of every hair cut log entry
    * Verification: We will manually verify that users can write down the details of every specific cut in the log


### Need to know
* This page must present enough key hair cut concepts that a user could learn all of them and then engage with a barber in surface level conversation about the technical details of the haircut they want (assuming they have a particular one in mind).
  * Verification: We will manually inspect the text content in the need to know page by impersonating a user persona of someone who is in need of knowledge instruction and evaluating how well they would be able to communicate their hair cut given only the knowledge we provide on this page.


### For all of the requirements, how will your verifications be integrated into your process? Will you run automated tests after every build? Before every commit? When will you conduct inspections and who will be involved?

We organized our branching strategy to promote good verification practices. We have a master branch for production code, a dev branch for staging changes, and feature branches for volatile development. We agreed as a group to never push broken code to master. We are treating our master branch as a live production environment. That is why we have dev, where we can stage our integrated changes and do testing in there before pushing to master. We will use pull requests to merge changes into master, and require that at least one other person review a pull request before accepting it into master.
