# Requirements

Format: Users must be able to (requirement)

### General requirements
* Users must be able to sign up and create a profile
  * Users must be able to obtain value from the website when they are not logged in.
  * Users must be able to obtain additional value from the website when they are logged in.

### Style Gallery
* Users, upon entering the Style Gallery, shall see a default set of hairstyles
  * Shears Sasquatch shall determine what styles to display to each user as their initial set of styles.
  * Each page should display 8 styles with paginations. 
  * Users must be able to flip through the paginations. 
  * If the user is not logged in or has not defined their characteristics, then we will display all styles ordered by popularity.
* Users must be able to click on each style to view more details pertaining to it.
  * On each click of the style, a content box pops up with further details regarding the style.
    * The details that show up are the same ones specified in the filtering requirement below
  * Users will be able to exit the modal by clicking anywhere else outside of the modal.
* Users must be able to filter out styles based on a set of defined characteristics. 
  * Characteristics must at least include the following:
    * Hair Length (Long, Short)
    * Hair Quality (Curly, Straight, Fuzzy)
    * Daily Maintenance Effort (High, Low, None)
    * Facial Hair (Yes, No)
    * Time to next Barber visit (range from 1 week to 4 weeks)
  * Should a user like to filter results, they may change the filter field(s) and on click of an “Update” button, the results will be updated accordingly.
* Users must be able to upvote or “like” a specific style
  * Users can “upvote” or “downvote” a specific style on the overview card or in the detailed modal view. 
* Users must be able to bookmark/un-bookmark (“star”) styles. 
  * Each style will have an accompanied “star” ☆. 
  * An empty star ☆ indicates an un-bookmarked style
  * A filled star ★ indicates a bookmarked style. 
  * On each click of the star changes whether or not a style is bookmarked. 

### Hair cut log (the “Hairy diary”)
* Users must be able to create a haircut record
  * Users must be able to upload images to their haircut log
  * Users should be able to tag a barber and/or stylist name
  * Users should be able to fill in field titled “What did you ask to get this haircut?”
  * The data is displayed on a card added to the Hairy Diary list.
* Users must be able to modify/delete haircut records
  * Ability to modify every field of the saved haircut. Also to delete it entirely.

### Need to know
* This page must present enough key hair cut concepts that a user could learn all of them and then engage with a barber in surface level conversation about the technical details of the haircut they want (assuming they have a particular one in mind).
  * Example concepts include, but not limited to:
    * Cut Texture
    * Hair Quality
    * Length
* Formatting should include links to parts of the same page so that navigation is quick.
* Definition of haircut terminology should be concise and easily understood
* Haircut terminology should be organized in a comprehensive manner (users should be easy to quickly locate a term)
