# AllTastesMatter - Requirements and Specification Document

[author[Choi] updated wiki at date[2020 Fri Oct 30 12:53:18]](https://github.com/swsnu/swpp2020-team5/wiki/Requirements-and-Specification/adb1c1f48dff3f4924caa548fcb391a4129bfb50)<br/>
[author[jongtaeklho] updated wiki at date[2020 Fri Oct 30 12:22:00]](https://github.com/swsnu/swpp2020-team5/wiki/Requirements-and-Specification/79c7641e3cc456c85b141f5824ef8de1d16c699f)<br/>
[author[Choi] updated wiki at date[2020 Fri Oct 30 11:49:37]](https://github.com/swsnu/swpp2020-team5/wiki/Requirements-and-Specification/b1372088982b73ea410fd24a27f707df171a2f02)<br/>
[author[Choi] updated wiki at date[2020 Fri Oct 30 11:37:05]](https://github.com/swsnu/swpp2020-team5/wiki/Requirements-and-Specification/faa945d883772b60b45d1ae941ea56dd20ff65c8)<br/>
[author[jongtaeklho] updated wiki at date[2020 Fri Oct 30 11:28:56]](https://github.com/swsnu/swpp2020-team5/wiki/Requirements-and-Specification/12de2d90b88e7d251cce8761743ecb1bc701d0ec)<br/>
[author[jongtaeklho] updated wiki at date[2020 Fri Oct 30 11:20:53]](https://github.com/swsnu/swpp2020-team5/wiki/Requirements-and-Specification/95957514a0bb7d82e78871195f13b475bcca6287)<br/>
[author[UGyeong] updated wiki at date[2020 Wed Oct 28 14:46:32]](https://github.com/swsnu/swpp2020-team5/wiki/Requirements-and-Specification/3aa5a0bf2595ddc849aeab631975747701630f03)<br/>
[author[UGyeong] updated wiki at date[2020 Wed Oct 28 14:43:05]](https://github.com/swsnu/swpp2020-team5/wiki/Requirements-and-Specification/55e57e9626d230a43e02d0887545408e0afe8283)<br/>
[author[UGyeong] updated wiki at date[2020 Wed Oct 28 14:40:28]](https://github.com/swsnu/swpp2020-team5/wiki/Requirements-and-Specification/f304199d521eb3e1b6161250f2b9c795e071042d)<br/>
[author[UGyeong] updated wiki at date[2020 Wed Oct 28 10:54:55]](https://github.com/swsnu/swpp2020-team5/wiki/Requirements-and-Specification/8edddfe5d74281432b4ddefabe2b5a1291709604)<br/>
[author[UGyeong] updated wiki at date[2020 Wed Oct 28 10:50:50]](https://github.com/swsnu/swpp2020-team5/wiki/Requirements-and-Specification/d23bf49b0a5d684f9aa92a80f1873ae7b91c87a1)<br/>
[author[UGyeong] updated wiki at date[2020 Wed Oct 28 10:43:08]](https://github.com/swsnu/swpp2020-team5/wiki/Requirements-and-Specification/eacc5e395dbf6aeba877c47489b37d33eeed1ee7)<br/>
[author[UGyeong] updated wiki at date[2020 Wed Oct 28 10:41:48]](https://github.com/swsnu/swpp2020-team5/wiki/Requirements-and-Specification/c20365d8fd30a9e23ee6da9f713fb09e12d94c48)<br/>
## Document Revision History

10/17/2020, version 1.0

## Project Abstract

 There are millions of restaurants out there, giving a hard time for people to choose a place they would really enjoy their food. To help this out, there have been numerous restaurant rating web services online available for everyone. However, the taste of individuals varies a lot. Therefore the general ratings for restaurants are not always helpful. 
 AllTastesMatter provides customers with their own personalized ratings of restaurants based on their own preference. With this service, we expect to resolve the problems such as credibility of general ratings and finally help customers effectively solve the everyday problem which is “What should I(or we) eat today?”. 

## Customer

 In general, everyone who is willing to find a good place to eat would be our customer. We expect customers would use our service as an individual or a group. As an individual, customers will get their own personalized ratings. And as a group, customers will get the ratings that reflect preference of every member of the group.


## Competitive Landscape

The exclusive main feature for our web service is providing a personalized rating for restaurants, for each individual customer.

features\service	kakaomap	Naver	mangoplate	diningcode	Ours

pop up keywords	X	X	X	O	O

get reviews from many sites	O	O	X	O	O

personalized ratings	X	X	X	X	O

* Kakaomap, Naver: These sites get reviews from many sites and show just average ratings of them. Also we cannot get any keywords of the restaurant in these sites.

* Mangoplate: This site gets and shows an average rating of the restaurant only based on reviews written in their platform. They induce people to write long reviews by giving monetary points or gifts to them. Maybe this is the idea that comes from incredibility and inconsistency of other platform reviews and cost of getting them, but this idea can be exploited by malicious users that write similar long reviews to different restaurants just for money or gift. Also this site does not provide keywords or personalized ratings.

* DiningCode: This site gets reviews from many sites and profess to be a big data search site. And they give keywords of the restaurant. But they don’t give personalized ratings so their average ratings don’t suit different people’s tastes.

* AllTastesMatter(Ours): Our site gives personalized ratings from people’s own preference vector and their reviews. And we also give keywords of the restaurant to get concrete information of its dishes. We get reviews and ratings from many other sites so like DiningCode, we will get meaningful information from them. Furthermore, we will get more accurate results by personalizing ratings.


## User stories


### Feature 0-a.  User Sign Up

*As a customer*  
*I want to sign up and make a new account*  
*So that I could use this service*  

#### Scenario

* <acceptance test 1>  
I want to sign up  

> At the ‘Sign-Up(1)’ screen  
WHEN the user gives an ID and PW following a certain format  
AND verifies the PW by entering the PW once more  
AND clicks the ‘Sign Up(회원가입)’ button  
THEN the ‘Sign-Up(2)’ screen opens  

> At the ‘Sign-Up(2)’ screen  
THEN the user should see a list of foods  
AND each food is depicted by an image and the name of the food  
AND the list of foods are predetermined, guaranteeing the (almost)fair distribution of keywords   
WHEN the user clicks all the foods preferred by him/her from the list  
THEN the clicked foods would be highlighted  
WHEN the user clicks the ‘Confirm(확인)’ button  
THEN the user is signed up, and the Main/Search screen opens  

#### Exceptions

* <acceptance test 2>
> At the ‘Sign-Up(1)’ screen  
WHEN the user gives an ID/PW that doesn’t meet the format, or gives an ID that was already taken,  
THEN the page informs what input is invalid.  
Given that user gives available ID and PW  
WHEN the verification PW does not match the given PW  
THEN the page informs the inconsistency of password inputs.   
WHEN the ‘Sign Up(회원가입)’ button is clicked with invalid inputs from above,  
THEN the page alerts an error informing the invalid inputs, and fails to sign up.  

* <acceptance test 3>
> At the ‘Sign-Up(2)’ screen  
WHEN the user selects nothing from list and clicks the ‘Confirm(확인)’ button,  
THEN the page alerts the user to ensure whether the decision was made on the user’s own will.  

### Feature 0-b. User Login

*As a customer*  
*I want to log in to my account*  
*So that I could have access to my personal data and settings.*  

#### Scenario
   

* <acceptance test 1>  
I want to log in

> At the login screen  
WHEN the user types in the appropriate user ID and password  
AND the user clicks the ‘Login(로그인)’ button  
THEN the user could log in and access the ‘Main/Search’ screen  

#### Exceptions

* <acceptance test 3>
> WHEN the user clicks the ‘Login(로그인)’ button with an input combination of invalid 	ID/PW,  
THEN the page alerts an error informing invalid inputs, and fails to log in.

* <acceptance test 4>
> WHEN the user clicks the ‘Login(로그인)’ button by leaving either one the ID/PW box empty  
THEN the page alerts an error, informing the lack of inputs, and fails to log in.

### Feature 1. Search restaurant by name / food name

*As a customer*  
*I want to search for specific restaurants*  
*So that I can look up the information of the restaurants I’m interested in*  

#### Scenario

* <acceptance test 1>  
I got a restaurant recommendation from my best friend, and I want to know whether this restaurant fits into my preference or not.

> At the Main/Search page.  
Given ‘Main/Search’ page is currently showing the ranked list of restaurants near  the currently set location.  
THEN the user sees the search bar on top of the sidebar.  
WHEN the user types the name of the recommended restaurant in the search bar and clicks the 'search'(검색) button    
THEN information and personalized rating for that restaurant appear at the top of the list  

 
* <acceptance test 2>  
I want to eat Sandwich today.

> At the Main/Search page.  
Given ‘Main/Search’ page is currently showing the ranked list of restaurants near the  currently set location.  
THEN the user sees the search bar on top of the sidebar.  
WHEN the user types ‘Sandwich’ in the search bar and clicks the 'search'(검색) button    
THEN the list of the sandwich restaurants shows up, sorted by the personalized ratings.  
 

#### Exceptions

* <acceptance test 3>  
> WHEN the user doesn’t give any input and clicks the ‘search’(검색) button,  
THEN the current page doesn’t change at all.

* <acceptance test 4>  
> WHEN the user searches a restaurant which is not in the currently set location,  
THEN the page shows the restaurant that has a similar name.   
WHEN there is no such restaurant,   
THEN the page shows  “There is no such restaurant near the currently set location.”  

### Feature 2. Changing the location data

*As a customer*  
*I want to select a specific location to search*  
*So that I can find preferred restaurants in certain locations, other than my set location*  

#### Scenario


* <acceptance test 1>  
User who lives in Gwanak wants to find a restaurant in Yeongdeungpo.

> WHEN the user’s location is currently set as Gwanak  
AND current main page shows the ranked list of restaurants in Gwanak  
AND the user sees the sidebar which has four button which are 'myinfo(내정보)', 'location(위치설정)', 'preference(취향설정)', 'food type(음식종류)'  
AND the sidebar shows myinfo tab as a default  
WHEN the user clicks the location(위치설정) button in the sidebar  
AND the user sees the location search bar  
AND the user enters Yeongdeungpo in the search bar  
THEN the user sees the lists of locations related to Yeongdeungpo  
WHEN the user clicks ‘1. Yeongdeungpo’ button and clicks the 'location-confirm'(확인) button  
THEN the location tab is closed and myinfo tab is open  
AND the user now can see the ranked list of restaurants in Yeongdeungpo  

#### Exceptions

* <acceptance test 2>  

> WHEN the user searches places invalid places(e.g. not a real place, or somewhere outside South Korea),  
THEN the user should get no results.

* <acceptance test 3>  

> WHEN the user clicks search without any input,  
THEN nothing should happen.


### Feature 3. Changing preference vector 

*As a customer*  
*I want to adjust my preference ratings by myself*  
*So that I could get personalized ratings that reflect the real-time changes in my preferences*  

#### Scenario


* <acceptance test 1>  
My friend wants to search for a restaurant with my ID.

> At the Sidebar's Preference tab
WHEN the user wants to temporarily change preference vector to eat specific food  
AND clicks 'Preference'(취향설정) tab button
THEN ‘Changing Preference’(취향설정)tab opens  
AND there are preference keywords and each preference keyword has own gage bar  
WHEN the user changes gage of which user wants to change preference  
AND clicks ‘Save’(저장) button  
THEN the changed preference vector temporarily saved
AND Sidebar goes to MyInfo tab  

#### Exceptions

* <acceptance test 2>  
> WHEN the user clicks other tab button without clicking ‘Save’(저장) button. 
THEN nothing should happen.


### Feature 4. Filter restaurants by category

*As a customer*  
*I want to filter the restaurants of a certain category(e.g. Korean, Japanese, Italian, etc.)*  
*So that I could choose only from restaurants of the category I’m interested in.*  
	
#### Scenario
   
* <acceptance test 1>  
I don’t feel good, some nice Korean food would cheer me up.

> WHEN the user is in the ‘Main/Search’ page.  
THEN the user sees the 'Food Type(음식 종류)' button on the side bar  
AND the side bar is showing myinfo(내정보) tab as a default  
WHEN the user clicks ‘Food Type(음식 종류)’ button  
THEN myinfo tab is closed and 'Food Type(음식 종류)' tab is open  
THEN user sees various kind of food type button  
WHEN the user clicks ‘Korean(한식)’ button  
THEN ‘Korean(한식)’ button becomes highlighted  
WHEN the user clicks ‘Save(저장)’ button  
THEN 'Food type(음식 종류)' tab is closed and myinfo(내정보) tab is open.  
AND the user sees updated Korean restaurants rank  
	
* <acceptance test 2>  
I feel like having some Chinese or Western dishes.

> WHEN the user is in the ‘Main/Search’ page.  
THEN the user sees the 'Food Type(음식 종류)' button on the side bar  
AND the side bar is showing myinfo(내정보) tab as a default  
WHEN the user clicks ‘Food Type(음식 종류)’ button  
THEN myinfo tab is closed and 'Food Type(음식 종류)' tab is open  
THEN the user sees various kind of food type button    
WHEN the user clicks ‘Chinese(중식)’ button  
THEN ‘Chinese(중식)’ button becomes highlighted  
WHEN the user clicks ‘Western(양식)’ button  
THEN ‘Western(양식)’ button becomes highlighted  
WHEN the user clicks ‘Save(저장)’ button  
THEN 'Food type(음식 종류)' tab is closed and myinfo(내정보) tab is open.  
AND the user sees updated Chinese or Western restaurants rank  

#### Exceptions

* <acceptance test 3>  
> WHEN the user miss-clicks a button and the button becomes highlighted  
THEN after the user clicks the button one more, the button becomes unhighlighted


### Feature 5. Logout

*As a customer*  
*I want to log out from this website.*  
*So that I could finish using this service.*  

#### Scenario

* <acceptance test 1>  
User manually changed the preference vector while using service today, and now wants to finish using this service.

> At any pages except Login page  
WHEN the user clicks ‘Logout(로그아웃)’ button  
THEN saving preference vector permanently popup opens  
AND there are yes button and no button  
AND if the user clicks yes button then temporarily changed preference vector is saved permanently  
AND if the user clicks no button then temporarily changed preference vector is not saved permanently  
AND after clicking yes or no button, it returns to the ‘Login’ page.  

* <acceptance test 2>  
User didn’t change the preference vector while using service today, and now wants to finish using this service.

> At any pages except Login page  
WHEN the user clicks ‘Logout(로그아웃)’ button  
THEN it returns to the ‘Login’ page  


### Feature 6. Rate restaurants

*As a customer*  
*I want to rate restaurants depending on my experience*  
*So that I could update my preference vector based on my own ratings*  

#### Scenario

* <acceptance test 1>  
I went to one restaurant and the food suited my palate. So I want to 
give high ratings for the restaurant and update my preference vector

> WHEN the user is in detail page of the restaurant  
THEN sees 5 white stars on the right of ‘rate(평가하기)’  
WHEN the user moves mouse so it hovers on the 5th star  
THEN sees 5 yellow stars on the right of ‘rate(평가하기)’  
WHEN the user clicks the 5th star
AND the user writes review on the 'review' text area, if the user wants to leave a review  
THEN gets alert window(평가 완료!)  
AND gets new preference vector updated on the rating  

*<acceptance test 2>  
I went to another restaurant but the food didn’t suit my palate. So I want to 
give low ratings for the restaurant and update my preference vector

> WHEN the user is in Detail page of the restaurant  
THEN sees 5 white stars on the right of ‘rate(평가하기)’  
WHEN the user moves mouse so it hovers on the 2nd star  
THEN sees left 2 yellow stars and right 3 white stars on the right of ‘rate(평가하기)’  
THEN the user clicks the 2nd star
AND the user writes review on the 'review' text area, if the user wants to leave a review  
THEN the user gets alert window(평가 완료)  
AND gets new preference vector updated on the rating  

### Feature 7. See restaurant information

*As a customer*  
*I want to see restaurant information*  
*So that I could get information about restaurant and decide whether to go*  

#### Scenario 

* <acceptance test 1>  
I want to see a specific restaurant’s ratings and review lists

> WHEN the user clicks specific restaurant image or title in Main/Search page  
THEN detail page of the restaurant opens  
AND there is restaurant’s representative food picture at the top  
AND there is restaurant’s name next to the picture  
AND there is restaurant’s rate below the restaurant’s name  
AND there is restaurant’s menu, opening hours and location.
AND there is ‘Rating’(평가하기) stars below the restaurant’s rate
AND there is 'review'(리뷰) text area, below the restaurant's 'Rating' stars
AND there is 'confirm'(확인) button, below the 'review' text area
AND there are keywords with different size that depends on frequency of each keyword  
AND there are reviews in the latest order from various sites  


* <acceptance test 2>  
I want to see detailed reviews about the restaurant

> At the detail page of the restaurant  
WHEN the user clicks the specific review in review lists  
THEN new window opens  
AND there is the review  


## Iteration Plan

 We will implement the main/search page and detail page at sprint 2 with best priority. Therefore, features related to these pages such as feature 1, 2, 3, 4 and 7 will be implemented at the next sprint.
 For further sprints, we will add additional features to expand user stories like:

•	User wants to snapshot the current preference vector because the current preference vector is giving a precise customized rating.

