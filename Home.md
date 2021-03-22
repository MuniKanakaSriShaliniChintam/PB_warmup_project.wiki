# **Principles of Big Data Management**<p>
# **Computer Science 5540 0001**

Team-7<p>
Muni Kanaka Sri Shalini Chintam(mcnhy@umsystem.edu)<p>
Manoj Desetty(mdkmy@umsystem.edu)<p>
Anudeep Reddy Thippireddy(atf9d@umsystem.edu)<p>
Ghadah Almousa(gfap7c@umsystem.edu)<p>
Santhosh reddy thada(stn60@umsystem.edu)<p>
Github link:https://github.com/MuniKanakaSriShaliniChintam/PB- <p>

                        Warm Up Project 
## Objective :how many news articles mention ‘united states’ at least three times in all news catgories(group by category)?

# Project Explanation:
![image_001](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image001.png)

 

We have done our project using the google collab so we first have to connect spark to google collab we can do it by first installing the pyspark and installing the java and setting the path where it have to installed. 

![image002](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image003.png)

 
Creating the spark session and it is entry point of any spark application and builder method is used for it creation getorcreate() would either create the new session or get any running session.

![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image004.png)
 
Here spark content is created and the application is being run locally.


![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image006.png)
 
Here we are connecting the google collab with my drive so that we can save our data directly to our drive.

![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image008.png)
 
In the first line we are reading the text file named ny.txt
In the second line we are reading the rdd data to the list.

![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image009.png)
 
We are creating another list h and adding all the non empty lines to the list.

![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image011.png)


![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image012.png)
 
 
Printing the whole list using the for loop.
![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image014.png)
 
Here we are creating the category list containing all the url’s.
![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image016.png)


![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image018.png)
 

 
Here we are using the urlib.parse library for extracting the group category and we are new list to store all the group categories and list name is cate.
![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image019.png)
 
Here in the cate list we have all the group categories and they are displayed above.

![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image020.png)

 
These the total number of group categories.

![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image021.png)

Here we are creating a new dictionary and storing the adding all the urls into the dictionary. And thereassociated data regarding to that url

![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image023.jpg)

![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image024.png)
 

 
Here we are creating a new dictionary and storing the categories and there associated articles into it.

![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image025.png)

 
These are the categories who are articles are being stored in the dictionary.

![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image026.png)


 
Here in this we are finding the count for occurrence of the united states in them and storing that value into the 


![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image027.png)

 
Here we are finding the categories who have united states occur in it more than 3 times. And the output would be like below and we creating two lists to store the categories and the count value.

![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image028.png)

 
Here by using the Tableau to visualize the categories and number of times the word united states has been occurred by using the bar graph and bubble chart.

![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image029.png)


![](https://github.com/MuniKanakaSriShaliniChintam/PB_warmup_project/blob/7d4488f232f7fe48698b05e5833a4f2f5ef172ab/Screenshots/image031.png)

 

 










