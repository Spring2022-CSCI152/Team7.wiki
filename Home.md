<h1> Mepo : FS-CSCI152-SP22-Team 7 </h1> <hr>
<h2> <strong> 1. Introduction </strong> </h2> 

<i> <b> 1.1 Purpose </b> </i>
<p> 
Mepo is a web based application that allows users to upload images or texts as posts. Then, user can categorize posts with similar contents into an album. For example, if user posted pictures and text quotes from high school, user can put all of them into an album that named High School to organize them better. The purpose of this project is to create a more personalized and organized social media platform that combine the key elements of Instagram, Twitter, Pinterest. The name Mepo is inspired by Memory Repository which allow user to put any sort of posts into a repository/album that has similar contents.  
</p>
  
<i> <b> 1.2 Scope </b> </i>
<p>
This web application is for anyone to share their memories through different types of posts and organize them in the way they like. Different types of image formats and text entries can be uploaded to the web application as posts. Users would have to create an account to access all functionalities including uploading images, text entry and even view other users' profile. The user would be prompted to an account creation page at first, the format of emails and password must be validated and unique in the database. For each posts the users can input the title, description and also tags. </p>
  
<i> <b> 1.3 Definitions </b> </i>  
<p>User - Someone that can upload images and text as post. Also, user can categorize the posts into album. </p>
<p> Album - A file to put all posts that have similar contents </p>


<i> <b> 1.4 Story Cards </b> </i>
<p> <b> <i> [Story Card 1] </i> - Account Registration </b> </p>
<p> <i> Description </i> - User creates account either with email and password or can create one with a google account with google authentication through a login form. </p> 
<p> <i> Test Cases: Mock Tests cases for user Auth </i> </p> 
<p> 1. Unique ID for each user </p>
<p> 2. Valid Password </p>
<p> 3. Valid Email  
<p> 4. Register with Google Page </p> 
<p> 5. Try to register user email only </p> 
<p> 6. Try to register with password only </p> 
<p> 7. Try to register with duplicate email and password </p> 
<p> 8. Show error messages for above cases </p> 
<p> <i> Notes: </i> User info or Google info are being stored in MongoDB </p>  
<p> 
<br> </br>
<p> <b> <i> [Story Card 2] </i> - Edit Post </b> </p>
<p> <i> Description </i> - User should be able to change the title, description, and tags of the post or delete post </p> 
<p> <i> Test Cases: </i> </p> 
<p> 1. Click Edit Post </p>
<p> 2. Modify the description, or tags, or title </p>
<p> 3. Click Save </p>
<p> 4. Refresh the page </p> 
<p> 5. See updated description or tags or title on the post </p> 
<p> 6. Delete the post should delete the post from database </p>  
<p> <i> Notes: </i> Depends on the Create Post function </p>  
<br> </br>
<p> <b> <i> [Story Card 3] </i> - Create Post </b> </p>
<p> <i> Description </i> - User should be able to click a button to add a post. This post could be uploaded as a plain text, image with text, or just a plain image. When making the posts the user could add tags. Once the post is listed they should have a distinct time stamp. </p> 
<p> <i> Test Cases: </i> </p> 
<p> 1. Upload images (png, jpeg, etc) </p>
<p> 2. Give error if image posted unsuccessfully </p>
<p> 3. Upload plain text and plain text with image </p> 
<p> 4. Once upload the posts should be in the correct file that was selected to go in </p> 
<p> <i> Notes: </i> The function depends on if there is a file created to be posted in. The size of each posts should be fixed based on the types of format (Images or text entry) </p>  
<br> </br>
<p> <b> <i> [Story Card 4] </i> - Files / Album </b> </p>
<p> <i> Description </i> - Before users post the images, they need to choose which file / album to put the images or create a new file / album. Users can sort the images based on the timestamp or the title of the post. These files / album could be set to private or public for privacy. </p> 
<p> <i> Test Cases: </i> </p> 
<p> 1. Create file/album </p>
<p> 2. Remove files/album </p>
<p> 3. Able to store the images </p> 
<p> 4. Sort the images by timestamps </p>
<p> 5. Sort the images by title </p>
<p> 6. Test if other profiles could see files if they are private </p>  
<p> <i> Notes: </i>  </p>  
<br> </br>
<p> <b> <i> [Story Card 5] </i> - Comments </b> </p>
<p> <i> Description </i> - Users able to leave comments on the posts. After users post their comments, they can edit the comments </p> 
<p> <i> Test Cases: Widget Tests </i> </p> 
<p> 1. Post comments </p>
<p> 2. Display username in each comment </p>
<p> 3. Edit the comment </p> 
<p> 4. Comments can not exceed a certain limit </p>  
<p> <i> Notes: </i>  </p>  
<br> </br>
<p> <b> <i> [Story Card 6] </i> - Login / Google Authentication </b> </p>
<p> <i> Description </i> - Users have a choice of logging into an account using their own email address and password or by using Google authentication. </p> 
<p> <i> Test Cases: Mock Test for Google Auth </i> </p> 
<p> 1. Correctness of email format </p>
<p> 2. Checking the existence of account </p>
<p> 3. Using the correct password for each distinct email account </p> 
<p> 4. Reload the page each time wrong credentials are entered </p>
<p> 5. User profile must be loaded up to date each time </p>  
<p> <i> Notes: </i>  </p>  
<br> </br>
<p> <b> <i> [Story Card 7] </i> - Tags </b> </p>
<p> <i> Description </i> - Users can tag their locations or use a prefix like "#" add the tags to their post. This can allow other users to search the posts with the same tags </p> 
<p> <i> Test Cases: </i> </p> 
<p> 1. Set a prefix for the tags </p>
<p> 2. Location choice is per the author's preference </p> 
<p> <i> Notes: </i>  </p>  
<br> </br>
<p> <b> <i> [Story Card 8] </i> - Like mechanism </b> </p>
<p> <i> Description </i> - Users will be able to like posts and the counter of these likes will be stored dynamically </p> 
<p> <i> Test Cases: Widget Test </i> </p> 
<p> 1. Like counter = 0 for new posts </p>
<p> 2. Counter increases by one with each click </p>
<p> 3. Only users with an account can like posts </p> 
<p> <i> Notes: </i> Like mechanism can be triggered by double tapping the post </p>  
<br> </br>
<p> <b> <i> [Story Card 9] </i> - Timestamp </b> </p>
<p> <i> Description </i> - Users will be able to see when a post was created as when a post is created a timestamp will be displayed. </p> 
<p> <i> Test Cases: </i> </p> 
<p> 1. Each post timestamp should be unique to each post </p>
<p> 2. Timestamp is date specific </p>
<p> 3. Ensure correct date is displayed </p>   
<p> <i> Notes: </i> Timestamps help with sorting by chronological order </p>  
<br> </br>
<p> <b> <i> [Story Card 10] </i> - Upload Image </b> </p>
<p> <i> Description </i> - Users will have ability to upload images to create a post </p> 
<p> <i> Test Cases: </i> </p> 
<p> 1. Upload image </p>
<p> 2. Unsuccessful image upload </p>
<p> 3. Accept different image formats </p>  
<p> <i> Notes: </i>  </p>  
<br> </br>
<p> 

<p> <b> <i> [Story Card 11] </i> - Integration testing </b> </p>
<p> <i> Description </i> - Use Integration testing to make sure login and like comment features work as intended </p>  
<p> <i> Notes: </i>  </p>  
<br> </br>


<hr> <h2> <strong> 2. Description </strong> </h2>

<i> <b> 2.1 Components </b> </i> 
<p>
There will be two main components that build Mepo. The client is the software that provides the Web Service. The next component is database, also known as the server side that will be tied to the client that could accessed through a network establishment. The two components will be communicating with each other by projecting data files to the client from our database. This action can be done through the clients user interface. 
</p>

<i> <b> 2.2 The Client </b> </i>  
<p>
Client in this project will be the application itself that communicates with the database. User will be allowed to upload pictures or text entry when they create a post. Each post will be categorized into albums. The client can update the information of the post including title, description, or tags by clicking Edit Post button.
</p>

<i> <b>  2.3 The Database </b> </i>  
<p>
The database will be made with Firebase that contains image, text entry. In addition, basic user info will also be stored in the database to display it on the User Interface. Editing post or profile info will update the information on database. 
</p>

<hr> <h2> <strong> 3. Requirements </strong> </h2>

<b> <i> 3.1 UI Requirements </i> </b>  
<p> UI Requirements: Login, Sign Up, Home Page, Mepo Profile/Create Mepos, Posts Page, Create Albums, Create Posts(images and blogs), Like Posts, Comment, Tag </p>
 
<p><b> ID: UIR1 - Login/Landing Page </b> 

* <p> <i>Description</i>: - <small> Here The user is prompted with a sign-up page where they can submit login information such as name, email, and passcode. User could also login using Google login. This user data will be stored in the database.</p>

* <p><i>Rationale</i>: - Registers the user to use the services and features Mepo provides </p>

* <p><i>Dependency</i>: N/A </p>

![](https://media.discordapp.net/attachments/940777797444595803/971886002949988362/Wireframe-Login.png?width=1073&height=663)
</p>

<p><b>ID: UIR2 - Sign Up </b>

* <p><i>Description</i>: - This page asks for the users Username, Email, password, and small bio to create and start their profile. Once the user signs up for Mepo then they have a saved account that allows them to login and use Mepo's services and features. </p>

* <p><i>Rationale</i>: - To create a Mepo user that could login and keep their information.</p>

* <p><i>Dependancy</i>: UIR1 </p>

![](https://cdn.discordapp.com/attachments/940777797444595803/971930443110830181/Wireframe-SignUp.png)
</p>	

<p><b>ID: UIR3 - Home Page</b>

* <p><i>Description</i>: - This is the main page that displays posts that are created. Users are able to interact with this page to view, like, and comment on other users posts. The user is also able to go on their profile page from here.</p>

* <p><i>Rationale</i>:  - To view other users posts and interact with the posts and reach other functionalities of Mepo. </p>

* <p><i>Dependency</i>: - UIR1, UIR2 </p>

![](https://media.discordapp.net/attachments/940777797444595803/971886002681577503/Wireframe-Feed.png?width=970&height=662)

</p>

<p><b>ID: UIR4 - Mepo Profile Page</b>

* <p><i>Description</i>: - User profiles shows users individual files/repos to give them an opportunity to view them as well as gives the user an option to create another one. The user could also navigate back to the home page to view their feed. </p>

* <p><i>Rationale</i>: - To view the contents of user repos and give user a chance to create more.</p>

* <p><i>Dependency</i>: UIR3</p>

![](https://media.discordapp.net/attachments/940777797444595803/971886003411378236/Wireframe-Profile.png?width=975&height=662)
</p>

<p><b>ID: UIR5 - Upload Post Page</b>

* <p><i>Description</i>: - Once the user clicks on the specific file/repo the user can then view the corresponding content that belongs within it. The user has an option to click and edit the post or add another post to the file. User can go home or back to profile page from here. </p>

* <p><i>Rationale</i>: -  To view users posts, edit posts, or create post.</p>

* <p><i>Dependancy</i>: UIR4 </p>

![](https://cdn.discordapp.com/attachments/940777797444595803/971886004036325426/Wireframe-Upload.png)
</p>	

<p><b>ID: UIR6 - Create Post</b>

* <p><i>Description</i>: - Page is accessible from the posts page. Here the title of the file is displayed. The user can include a title for the post, a description, tags, and to upload an optional picture. The profile page and home page is accessible from here.</p>

* <p><i>Rationale</i>: - To create a new post by filling out certain fields and posting it under the specified file.</p>

* <p><i>Dependancy</i>: - UIR4, UIR5 </p>

![](https://cdn.discordapp.com/attachments/940777797444595803/945928026418479104/Screen_Shot_2022-02-22_at_10.20.11_PM.png)
</p>	

<p><b>ID: UIR7 - Comments </b>

* <p><i>Description</i>: - Once user clicks the comment button under another users post a text box appears to add your comment. The user then clicks posts to upload the comment under the image. </p>

* <p><i>Rationale</i>: - To comment under other users posts to be viewed by other users</p>

* <p><i>Dependancy</i>: UIR3, UIR4, UIR6 </p>

![](https://media.discordapp.net/attachments/940777797444595803/972693652134563900/unknown.png)
</p>	

<p><b>ID: UIR8 - Search/Explore page </b>

* <p><i>Description</i>: - Users are allowed to search or explore posts uploaded by other users. Users have the option to follow other users through explore page. </p>

* <p><i>Rationale</i>: - Allow users to explore posts uploaded by other users </p>

* <p><i>Dependancy</i>: UIR3, UIR4 </p>

![](https://cdn.discordapp.com/attachments/940777797444595803/971886003633668236/Wireframe-Search.png)
</p>	

<p><b>ID: UIR9 - Notification page </b>

* <p><i>Description</i>: - Users get notifications when they have new follower and like or comments on their posts. </p>

* <p><i>Rationale</i>: - Act as notification center for user on different activities </p>

* <p><i>Dependancy</i>: UIR3, UIR4 </p>

![](https://cdn.discordapp.com/attachments/940777797444595803/971886003210027029/Wireframe-Notification.png)
</p>	


<i> <b> 3.2 Functional Requirements </b> </i>

<p><b> ID: FR1 </b></p>
 
<b> Upload Image </b>  
* <i> Description </i>: User will be able to upload image as post on this platform. Images uploaded will be stored in our database

* <i> Dependencies</i>: FR5 


<p><b> ID: FR2 </b></p>
 
<b> Firebase </b>  
* <i> Description </i>: The database that store the all the information including user credential and user uploads.

* <i> Dependencies</i>: N/A 


<p><b> ID: FR3 </b></p>
<b> Registration </b> 

* <i> Description </i>: User creates an account by registering with email address and create the password for the account. The credential will be stored in our database. 

* <i> Dependencies</i>: FR2


<p><b> ID: FR4 </b></p>
<b> Create File </b> 

* <i> Description </i>: User can create a file and place multiple posts to categorize posts that have related topic 

* <i> Dependencies </i>: FR2


<p><b> ID: FR5 </b></p>
<b> Create Posts </b> 

* <i> Description </i> : User can create post by uploading image and add description to the post, then post it to share with other users.

* <i> Dependencies </i>: FR2


<p><b> ID: FR6 </b></p>
<b> Timestamp </b> 

* <i> Description </i>: Each uploaded post will have unique time stamp that record the time and date each post is uploaded. User will be able to sort the posts by timestamp (Newest to Oldest / Oldest to Newest) 

* <i> Dependencies</i>: FR5


<p><b> ID: FR7 </b></p>
<b> Edit Posts </b> 

* <i> Description </i>: User can edit the posts after they created one. There are multiple functions for edit posts including modifying the title, or description, or tags of the posts. Or even deleting the post. 

* <i>Dependencies</i>: FR2


 <p><b> ID: FR8 </b></p>
<b> Tags </b> 

* <i>Description</i>: User can include multiple tags on the post that are related to the post.  

* <i>Dependencies</i>: FR5


<p><b> ID: FR9 </b></p>
<b> Comments  </b> 

* <i> Description </i>: User can comment on posts of other users. The comments along with the timestamp of the comment will be stored in database. The comment and the username of the user that post the comment along with the timestamp will be retrieved from the database and displayed to the public. 

* <i> Dependencies </i>: FR2


<p><b> ID: FR10 </b></p>
<b> Like Counter  </b> 

* <i> Description </i>: Each post has a like counter that count the number of likes each post have. Whenever user like or unlike the post, the count will store in the database. Total number of likes will be retrieved from the database and displayed publicly on the post.  

* <i> Dependencies </i>: FR2


<i> <b> 3.3 Non-Functional Requirements </b> </i>

<p><b> ID: NFR1 </b></p> 
<b> Responsive Web Design </b>

* <i> Description </i>: The layout of a web page should be different and compact when the size of windows has increased or decreased. 

* <i> Rationale </i>: The size of windows would be resized, so responsiveness of the web page should be carefully designed to show all necessary functions and information of the web page regardless of the size of windows. 


<p><b> ID: NFR2 </b></p> 
<b> Account Security </b> 

* <i> Description </i>: Passwords and accounts must be validated through the database, the format of emails should also be checked and verified.

* <i> Rationale </i>: If the security check is not valid, functions of the web application cannot be accessed 


<p><b> ID: NFR3 </b></p> 
<b> Network/Database connectivity </b> 

* <i> Description </i>: Creating a pipeline/route that connects the UI to the database.

* <i> Rationale </i>: If there is no efficient connection between the two there is no way to store user data as well as be able to process the backend code from the UI.


<hr> <h2> <strong> 4. Diagrams </strong> </h2>

<p> 
<p>Class diagram</p>
 
![](https://media.discordapp.net/attachments/940777797444595803/972707718408306729/unknown.png)

<p>Sequence diagram</p> 

![](https://media.discordapp.net/attachments/940777797444595803/971886002421522432/Sequence_Diagram.png?width=645&height=662)

<p> Use Case diagram </p> 

![](https://media.discordapp.net/attachments/940777797444595803/972690732299190352/unknown.png?width=711&height=677)
</p>