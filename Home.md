# Welcome to The Python Mood Ring! 
### See [GitHub Repository](https://github.com/akummins/softwareprojectfall2020) & [README](https://github.com/akummins/softwareprojectfall2020/blob/master/README.md)  
### [View the App here](https://python-mood-ring.herokuapp.com/)
***
Our website began with a strange coincidence of both Allyson and Blake both having similar ideas for the project. It must have been because we are both notebook and bullet journal gurus, that we decided we wanted to make a digital bullet journal for anyone to use. The idea of the bullet journal is very broad and has many features such as mood tracking, goal tracking, open ended writing, drawing, and much more. Because of the scope of the project we decided to narrow down to the mood tracking feature. Essentially, the idea was to allow people to go onto the website and record journal entries and their mood. The website would then store that information and provide a resource based on the person’s mood to enhance their day.   

Quickly, however, we both realized that storing journal entries was not practical for this project and would require storage space for each user to keep their information, which is way out of our learning thus far. In response, we decided to take the overall premise of the idea and create “The Python Mood Ring”. The website works like a typical mood ring where based on the person, the ring will change colors and tell you what your mood is: sad, happy, excited. To put a little coding twist on it we decided to let users talk about their day and then the app would decide what their mood was based on the description of their day. Once that mood was then evaluated the application would provide a resource to make their day better as previously intended for the bullet journal idea.   

Once we decided on the final idea it was time to start putting it into code. We first wrote down the basics of how the app would function using pseudo code. This consisted of:  
1. Taking an input of the users day
1. Running that input through a sentiment analyzer
1. Taking the output from sentiment analysis into an if statement that has different variables for positive tone, neutral tone and negative tone to decide on the mood from 4 options: Excited, Happy, Sad, Depressed. (For example, Happy would have a higher positive rating and lower negativer rating.)
1. Mood is decided
1. On another page, creating a database for each mood that uses an API to connect to a resource that can be printed out for the user to see.
1. Now that mood is decided, showing the user a new page that tells them their mood and displays the resource from the corresponding mood API.

__Screenshot of User View__  
![Python Mood Ring](https://github.com/akummins/softwareprojectfall2020/blob/master/Python%20Mood%20Ring.JPG)
***
We work very well doing partner coding where one of us is controlling the code while the other person comments and does research to help along. We have found this to work really well as we are both very collaborative and bounce ideas off each other all the time. Most of the coding was fairly easy as we did many exercises in our class that were similar to the goals we wanted to achieve, but we did hit many roadblocks with the APIs. It was difficult to find an API that suited the mood we were trying to compliment and documentation for each API was very different. Another challenge was how the code printed out in HTML from python. This caused formatting issues. Once we finished coding and started testing the app we quickly realized that we forgot to take into account what would happen if the mood was not distinguishable, basically having a high neutral tone rating. All we had to do to combat this was to create an else statement in the if statement for each mood that put those who were not distinguishable into a separate category, with an output that said that their emotions were too much to handle. A little humor there. Here is a list of the API’s we used for each mood and why we chose them:  
1. Excited: [Taco Randomizer](https://github.com/evz/tacofancy-api) (provides a random recipe for a delicious taco)
     * We chose this API because we thought that when someone is in an excited mood they would want something productive and enjoyable. So what better thing than to make a new type of taco!?
1. Sad: [Dog CEO](https://dog.ceo/dog-api/) (shows a random picture of an adorable dog)
     * We chose this API because it is a proven fact that people get a little bit happier when they see a picture of an adorable furry friend. 
1. Depressed: [Cat Fact](https://alexwohlbruck.github.io/cat-facts/docs/) (provides a random fact about the felines of the world)
      * We chose this API because not only are cats so cute, but they are also hilarious animals. Nothing better than to boost your super down mood than with a fact about cats. 
1. Happy: [Dad Jokes](https://rapidapi.com/KegenGuyll/api/dad-jokes) (provides a random hilarious joke your dad would tell)
      * We chose this API because when you're happy, you want to laugh and have fun. So, in response we decided to provide a joke to make you laugh in your happy mood. 

Once the code was all put together and tested we made the website look a little prettier than it was before to make it exciting to look at and fun to interact with. We did this by making the title letters rainbow as a homage to the original mood ring to add a little fun. The text box to input is also adjustable depending on how much information each user decides to provide. In the end, we had a wonderful time discovering fun ways to make people laugh, smile and just have a better day, all through code. We hope that with this website, the world can feel a little bit better in these hard times. 