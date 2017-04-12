## Problem

Haircuts are a key part of every man’s grooming habits. According to Modern Salon’s 2015 Men’s Grooming Study, the average time between haircuts for men is between 3.8 to 5.1 weeks (Soble, 2015). According to our research, men don’t use the same barber every time they get a haircut. They often do not remember exactly what the barber did for them last time, and have a hard time understanding everything that is involved with determining, defining and communicating the haircut that they want. 

One of the fundamental issues that men have with getting a haircut is that they do not know what they want. The majority of men that we talked to during our research did not know how to determine what hairstyle would look good on them or even what hairstyles they should try out. There are a very large number of men’s hairstyle currently available and new ones are being created every year. According to Men’s HairStyle Trends, “Young men are willing to try something new each time they visit the barbershop in hopes of standing out amongst the crowd.” (“Men’s Hairstyles 2017”, 2016) 

Another issue that men have when it comes to haircuts are that they have a difficult time communicating to their barber the type of haircut they want. In our research, we found that men are not very familiar with the terminology used to describe a haircut. In addition, the exact meaning behind the terminology varies from barber to barber. Additionally, men have trouble remembering what was done on their last trip to the barbers, let alone what the barber did four months ago that they really liked and want to go back to. Finally, barbers may not explain exactly what they did for a haircut. It is hard to capture and remember every little detail when barbers add their own touch of inspiration or have varying interpretations of the look a customer loosely described. 

According to multiple informants, along with our own research, men would benefit from having a way in which to learn about terminology, determine suitable haircuts, and communicate effectively  in order to get the haircut they want every time they visit a barber.


## Solution

In order to solve the problem outlined above, we designed a responsive webpage named Spark Clips that will make the total haircut experience easier for men. The Spark Clips webpage has three main functions; 1) inform users about key information they need to know prior to getting a haircut, 2) provide detailed information about different hairstyles, and 3) provide a database where users can store detailed information about past haircuts. 

**Need To Know**

The Need to Know section (Figure 1) is a repository of information. It is a collection of key concepts that every male should know before walking into a barber shop. It is a primer document that lays out the key concepts without diving into excruciating detail. It is meant to be concise but informative.

We hope to guide our users towards this section by making it the very first link in the navbar (when reading from left to right). Although not a strict requirement, we would like our users to be informed about these concepts before they tackle the other features of our site. The webpage will include a table of contents list on the left side that will allow users to quickly navigate to selected parts of the page. 

**Gallery**

The Gallery (Figure 2) is a page that will allow users to find haircuts they are interested in. By default, the page displays all of the haircuts available in our database in rows of three.  
* Each hairstyle is presented in a “Card” format with a reveal feature that slides in with details regarding the hairstyle. 
* By default, all the hairstyles are displayed to the user sorted by popularity (calculated by amount of upvotes).
* On the right hand side is a filter panel for users to filter based on style characteristics, such as Length, Maintenance Effort, Facial Hair, Hair Quality. Hairstyle cards will be displayed upon users’ selected filters. 
* On a click of the card, users will be brought to a detailed page regarding the hairstyle (Figure 3).
* “The Fly” is the hairstyle we assumed our user picked, neighbored with a hollowed heart that is the upvote count (which will fill up if the user clicks (votes) on it).  
* Just next to the Hairstyle title is a picture of the style. 
* The content page is split into a left and right side:    
1. Left-most: on the very left-most style is a “Back” button that brings users back to the filtered results of hairstyle cards  
2. Left: Description/Instructional side that has the following sections:  
a) **Description** section regarding the hairstyle, recent trends, and highlights.  
b) **How to get this style** section regarding what to tell your barber to get this style, as well as how to style it at home.   
c) **Keep in mind** section tells users what to note about this style, including maintenance time and recommended follow-up barber appointment and more.   
3. Right: Checklists section, inspired by a recipe book, presents a formatted checklist regarding what is needed to get this style as well as who suits best with this hairstyle:  
a) **Requirements** section: tangible and intangible stuff that user needs, including but not limited to gel, time, hairdryer, comb.    
b) **Best Suits** section: checklist that shows what facial or bodily features best fit this hairstyle  
4. Right-most: The filter panel - on change of each filter, users will be brought back to the cards page with an updated search result. 

**Haircut Log**

Users will have the option to create their personal profile, using an email as a username and a secure password, that will allow them to keep a running log of the haircuts they have received.The haircut log (Figure 4) is a page that enables users to track and view their haircut history. Every time they get a haircut, they can add a log entry regarding their experience, including their likes and dislikes. They can upload before and after pictures to their log entry, as well as add metadata about the haircut (location, barber, hair cut style, etc…).

After they've begun tracking their haircut with the logger, they will be able to compare different haircuts that they've experimented with so they can figure out which one they liked the most. They will also be able to communicate how to perform that cut by showing the log entry they want to reproduce to another barber.


## Sources

Soble, S. (2015, August 18). The 2015 Men's Grooming Study - News. Retrieved April 11, 2017, from http://www.modernsalon.com/article/32342/the-2015-mens-grooming-study 

Men's Hairstyles 2017. (n.d.). Retrieved April 11, 2017, from http://www.menshairstyletrends.com/mens-hairstyles-2017/  

## Mockups

![Figure 1 Need To Know](https://github.com/sheared-sasquatch/sparkclips/blob/master/Design%20Spec%20Images/Figure%201_Need%20to%20Know.jpg)
Figure 1. Need To Know 

![Figure 2 Gallery Thumbnails](https://github.com/sheared-sasquatch/sparkclips/blob/master/Design%20Spec%20Images/Figure%202_Gallery%20Thumbnails.jpg)
Figure 2. Gallery Thumbnails

![Figure 3 Gallery Detailed](https://github.com/sheared-sasquatch/sparkclips/blob/master/Design%20Spec%20Images/Figure%203_Gallery%20Detailed.jpg)
Figure 3. Gallery Detailed

![Figure 4 Haircut Log](https://github.com/sheared-sasquatch/sparkclips/blob/master/Design%20Spec%20Images/Figure%204_HairCut%20Log.jpg)
Figure 4. Haircut Log
