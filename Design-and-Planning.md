  Rev. 1.0 2020-10-31- initial version  
  Rev. 1.1 2020-11-08- add SignUp and Change the structure of components related to signing up.

# 1. System architecture  
  
  
![MVT_MODEL](https://github.com/magnolia93/swpp-project-files-wiki/blob/main/MVT_model_2.png)   

> We will use MVT model learned from our class. Model and view are based on Django structure. Those have a role of interacting with DataBase and outer Sites like Naver and Kakao. We will get keywords and reviews from these sites periodically. Template is for user interacting with our service. This is based on JavaScript, React/Redux. 


# 2. Views(Templates in our architecture)  
![VIEW_DESIGN](https://github.com/magnolia93/swpp-project-files-wiki/blob/main/View_design.png)  

## **Specs of pages**  

1) Sign in page
- Sign in registered users
- Get 'User email', 'User password' as inputs
- On clicking sign in(로그인) and is verified, sign in as the given user.
- When signed in, navigate to 'Main page'
- On clicking sign up(회원 가입), navigate to 'Sign up page 1'

2) Sign up page
2-1) Sign up page 1
- Sign up a new user
- Get 'User name', 'User email', 'User password', 'Verify user password' as inputs
- All inputs have to be given to move on
- If the user clicks next(다음) button, navigate to 'sign up page 2'
2-2) Sign up page 2
- Survey the user's preferences of food
- The user is given several pictures and names of food
- The user is required to click(highlight) ALL of the foods the user likes
- On clicking done(가입 완료), the user is signed up to the service, and navigated back to 'Sign in page'

3) Main page
- Display the list of restaurants meeting the searching conditions set in the sidebar tabs
- Each restaurant entry shows: 
    Name
    Thumbnail Photo
    Food categories
    Customized rating
    Customized rating rank
    Notable dishes & Prices of those dishes
of the restaurant
- The listed restaurants are sorted by the Customized ratings
- The number of entries called at once is limited (e.g. up to 10 entries at once) - the user may call more entries by clicking the more(더보기) button
- On clicking each restaurant entry, navigate to the 'Detail page' of the dedicated restaurant

4) Detail page
- Display the detailed information of a single restaurant
- Each restaurant detail page shows:
    Name
    Address
    Entire menu
    Service hours
    Main keywords
    Thumbnail Photo
    Food categories
    Customized rating
    Difference between the customized rating and the average rating
    User Reviews from:
        #AllTastesMatter (this service) (except for the ones written by the signed in user)
        Naver
        Kakao
    - Each user review shows:
        name (User names from Naver/Kakao would be mostly hidden, e.g. mushypeas -> m*****s)
        comment
        written date
        user rating in stars & number
- On clicking the map(카카오맵) link next to the address, navigate to a Kakaomap link, showing the restaurant's specific location

5) Sidebar
- After signing in, the Sidebar always resides on the left of the screen, until the user signes out and goes back to the 'Sign in page'
- The sidebar controls the overall flow of the searching process by the following tabs
  
5-1) My info tab
- Always display a greeting message for the user, and the sign out(로그아웃) button
- The remaining contents displayed by the 'My info tab' differs from the 'Main page' to  the 'Detail page'
- On the 'Main page':
- There is nothing practical specifically planned for the 'My info Tab' yet, simply showing a brief introduction of the web service
- On the 'Detail page':
- The user could add/edit/delete reviews for the restaurant shown on the 'Display page'
- By clicking the image of the star, the user could choose how much start to rate for the new review
- The user could write a comment (optional) for the new review
- By clicking the submit review (리뷰 작성) button, the user could save the new review on the server
- By clicking the edit (수정) button of a saved comment, the user could edit past comments from the review writing section
- By clicking the delete (삭제) button of a saved comment, the user could delete past comments from the server

5-2) Location tab
- Initially, the tab shows user’s current location.
- The user get candidate list searched by name.
- User clicks one of the candidate list then user’s current location is changed to that location. 

5-3) Food category(Filter) tab
- Initially, the tab shows user’s current food category with selected and unselected foodType buttons. 
- We can select multiples of food categories by clicking foodType buttons.
- We can unselect foodType by one more clicking.
- After selecting foodTypes, we can save food category filter by clicking confirm-button.  

5-4) Preference vector tab
- Initially, the tab shows user’s current preference vector.
- The user can change the current preference vector by moving the gauge.
- When the user clicks the confirm button, the ranked list of restaurants that reflects the changed preference vector will appear.


# 3. Frontend Design
![FRONTEND_DESIGN](https://github.com/magnolia93/swpp-project-files-wiki/blob/main/Frontend_components.jpg)  
 

## Container  
### Directory: MainPage/  
  
### **•	MainPage**  

**state:**

**method:**
- subComponent:  
- SideBar(sidebar): Shows sidebar on left side. This gets props(restaurantID=-1).  
- RestaurantSummary(restaurant-summary): Gets props(name, rating, image, foodCategory, restaurantID) and shows restaurant summary.  

**props:**

- selectedRestaurantList: Restaurant list searched by search word.  
- onGetRestaurantList(str:props.params.searchWord): Calls getRestaurantList() with argument to get nearby restaurant’s information whose name corresponds to searchWord.  
  
  
### Directory: DetailPage/  

### **•	Detailpage**  
  
**state:**  

**method:**  
	
**subComponent:**
- text (name): Selected restaurant’s name.  
- text (food-category-text): Selected restaurant’s food category.  
- text (open-time): Selected restaurant’s opening hours.  
- text (menu): Selected restaurant’s menu.  
- text (rating): Selected restaurant’s customized rating.  
- text(rating-difference): Difference between customized and original   
- img(food-image): Selected restaurant’s most popular menu.  
- img(up-arrow): Shows up arrow when customized rating of selected restaurant is higher than average rating of selected restaurant.   
- img(down-arrow): Shows down arrow when customized rating of selected restaurant is lower than average rating of selected restaurant.ratings.(=customized - original)  	
- Keywords (keywords): Gets props(keywordsList). And shows selected restaurant’s keywords  
- a(hyperlink tag: location-link): HyperLink to the location of the restaurant.   
- ReviewList(review-list): Selected restaurant’s review lists  
- SideBar(): Sidebar on left side of the page. This gets props(restaurantID=this.restaurantID).  

**props:**
- selectedRestaurant  
- onGetRestaurantDetail(int: restaurantID): Calls getRestaurantDetail(this.props.match.restaurantID) to get restaurant detail.  
  
  
### **•	ReviewList**  
  
**state:**
- currentReviews: <Type: dict(key=siteName,value=list>: current review list.  
- selectedTab: <str(siteName)>  show reviews of siteName.  

**method:**
- onClickTabButtonHandler(str(siteName)): Changes state.selectedTab to sitName.  

**subComponent:**
- Review: Get props(content). and Shows the review content.  
- button(‘naver-tab-button’) : Calls onClickTabButtonHandler(str(siteName))  
- button(‘kakao-tab-button’): Calls onClickTabButtonHandler(str(siteName))  
- button(‘atm-tab-button’): Calls onClickTabButtonHandler(str(siteName))  

**props:**
- selectedReviews<Type: dict(key=siteName,value=list>: Reviews of selected restaurant  
- onGetReviews(int: restaurantID): Calls getReviews(int: restaurantID)  
	
  
### Directory: SideBar/  
### **•	SideBar**   

**state:**
- searchWord: <Type: str> Current search word typed by user  
- tabMode: <Type: str> tab navigation  

**method:**
- onClickSearchButtonHandler(): Pushes history to /main/:state.searchWord.  
- onClickTabButtonHandler(str: tabMode): Changes state.tabMode to tabMode. By tabMode, renders MyInfoTab, LocationTab, FoodCategoryTab or PreferenceVectorTab  
- onClickLogoButtonHandler(): Resets state.searchWord and pushes history to main search page, e.g. /main/.  

**subComponent:**
- input(search-input): Gets search word from user and gives it to state.searchWord.  
- button(search-button): Calls onClickSearchButtonHandler() when clicked.  
- button(my-info-tab-button): Calls onClickTabButtonHandler(‘myInfo’) when clicked.  
- button(location-tab-button): Calls onClickTabButtonHandler(‘location’) when clicked.  
- button(food-category-tab-button): Calls onClickTabButtonHandler(‘foodCategory’) when clicked.  
- button(preference-vector-tab-button): Calls onClickTabButtonHandler(‘preferenceVector’) when clicked.  
- button(logo-button): Calls onClickLogoHandler() when clicked. This has src image of our logo.  
- MyInfoTab(my-info-tab): This shows user’s current status() and enables user to logout. This gets props(props.restaurantID).  
- LocationTab(location-tab): User can change search location in this tab.  
- FoodCategoryTab(food-category-tab): User can change user’s food category to search in this tab.  
- PreferenceVectorTab(preference-vector-tab): User can change preference vector in this tab.  

**props:**
- restaurantID: In MainPage this is -1, in DetailPage this is real restaurant id.  
  
### **•	MyInfoTab**
  
**state:**   
- rating:<Type:int>  
- content:<Type:str>  

**method:**  
- onClickSignOutHandler(): Calls props.onGetSignOut() to logout.  
- onClickConfirmHandler():Calls onPostMyReview(float: state.rating,str: state.content), int: restaurantID)).  

**subComponent:**  
- text(name): User’s name.  
- text(welcome-text): this shows welcome message in MainPage.  
- input(review-input): Gets user’s review content input and changes the state.content.   
- img(welcome-img): this shows welcome image in MainPage.  
- button(sign-out-button): Calls onClickSignOutHandler() when clicked.  
- button(review-confirm): Calls onClickConfirmHandler().  
- reactstars(rate-star): Change the state.rating when clicked.  
- MyReivew(my-review): this shows each review. This gets props(reviewID, content, createTime).  

**props:**  
- selectedUser: User info(name)  
- myReviewList:  
- onPostMyReview(int: restaurantID, string: content, float: rating, Date: createTime): Calls postMyReview to leave rating and review of selected restaurant.  
- onGetUser(): Calls getUser() to get user info(name).  
- onGetSignOut(): Calls getSignOut() to sign out.  
- onGetMyReviewList(restaurantID):Calls getMyReviewList(restaurantID) to get my review list of selected restaurant when props.restaurantID is not -1.  
- restaurantID: In MainPage this is -1, in DetailPage this is real restaurant id(not negative).  
  
### **•	LocationTab**    

**state:**  
- CurrentLocationInput: <Type: str> Current location typed by user.  
- locationCandidateList: <Type: List of dictionaries> Current location candidates searched by currentLocationInput.  

**method:**  
- onChangeLocationInputHandler(): Brings several location candidates.  
- onClickLocationCandidateHandler(dictionary:locationCandidate): Calls props.onPutSearchLocation(locationCandidate) and makes currentLocationInput blank.  

**subComponent:**  
- text(user-search-location): Shows current user’s searchLocation.  
- input(location-input): Gets location to search from user and gives it to state. currentLocationInput.  
- button(location-candidate-button): Exists for each location candidate. This shows each location candidate’s address_name and calls
 onClickLocationCandidateHandler with each location candidate when clicked. (*This is from Kakao API, so naming convention is different from us)  

**props:**  
- currentSearchLocation: Current user’s search location.  
- onGetSearchLocation: Calls getSearchLocation() to get currentSearchLocation.  
- onPutSearchLocation(dictionary:searchLocation): Calls putSearchLocation() to modify user’s search location.  

### **•	FoodCategoryTab**  
  
**state:**  
- foodCategory: <Type: dictionary(key=str, value=bool)> Current food category in this tab.  

**method:**   
- onGetFoodCategoryHandler() : Calls props.getFoodCategory()  to get user’s current food category.  
- onClickFoodTypeHandler(str:foodType): Toggles state.foodCategory[foodType].  
- onClickConfirmHandler(): Calls props.onPutFoodCategory(state.foodCategory) to confirm the change of user’s foodCategory.    

**subComponent:**  
- button(food-type-button:src=food-image, text=food-type): Shows red-filled image if selected, else empty image. Calls onClickFoodTypeHandler with its text when clicked.  
- button(confirm-button): Calls onClickConfirmHandler(), when clicked.  

**props:**  
- onGetFoodCategory(): Calls getFoodCategory() to get user’s current food category for initial showing.  
- onPutFoodCategory(dictionary:foodCategory): Calls putFoodCategory(foodCategory) to modify user’s foodCategory.  
	  
### **•	PreferenceVectorTab**  
  
**state:**  
- currentPreferenceVector: <Type: dictionary(key=str, value=int)> current preference vector in this tab.  

**method:**  
- onChangeFactor(str:factor, int:value): Changes the value of selected factor in the state.currentPreferenceVector with argument value.  
- onClickConfirmHandler(): Calls onPutPreferenceVector(state.currentPreferenceVector) to change user’s preference vector.  

**subComponent:**  
- range(factor): Calls onChangeFactor(str:factor, int:value) when bar is moved by user.  
- button(confirm-button): Calls onClickconfirm() when clicked.  

**props:**  
- currentPreferenceVector: current user’s preference vector.  
- onGetPreferenceVector(): Calls getPrefenceVector to get user’s current preference vector.   
- onPutPreferenceVector(dictionary:preferenceVector): Calls putPreferenceVector() with preferenceVector to modify user’s preferenceVector.  

### Directory: SignUp/
### **•	SignUp**  
  
**state:**  
- mode:<Type:str> (‘ID’ or ‘Preference’, default is ‘ID’)  

**method:**  
- onChangeStageHandler(dict:userInfo): Gets userInfo(username, password, email) from CreateID, hands in them to CreatePreferenceVector to sign up. Changes state.mode from ID to Preference also.  

**subComponent:**  
- CreateID(create-id)  
- CreatePreferenceVector(create-preference-vector)  


**props:**  
  
### **•	CreateID**  
  
**state:**  
{  
- userInfo: {  
			username:<Type: str>   
			email:<Type:str>,   
			password:<Type:str>,  
			foodList:<Type:dict(key=str, value:bool)>  
                          },  
- verifyPassword:<Type:str>,  
- mode:<Type:str> (‘ID’ or ‘Preference’, default is ‘ID’)  
        
}  
  	
**method:**  
- onClickConfirmHandler(): Changes mode of state to CreatePreferenceVector to show CreatePreferencVector e.g. call props.onChangeStateHandler(state.userInfo).    

**subComponent:**  
- input(username-input): Changes username of state.userInfo.  
- input(email-input): Changes email of state.userInfo.  
- input(password-input): Changes password of state.userInfo.  
- input(verify-password-input): Changes verifyPassword of state.  
- text(verfiy-password-sentence): If the verify-password-input’s value is not equal to username-input’s value, then this shows warning sentence(‘Password not verified.’). Else, password is verified.  
- button(confirm-button): Calls onClickConfirmHandler() to change mode if input values are valid(every input is given(not blank) && password is verified). If input values are not valid, this button is disabled.  

**props:**  
- onChangeStageHandler(dict: userInfo)  

  
### **•	CreatePreferenceVector**
  
**state:**  
- foodList:<Type: list of bool>
  
**method:**  
- onClickFoodHandler(int:foodIndex): Toggles value of selected food in the state.foodList[foodIndex].
- onClickConfirmHandler: Calls onPostSignUp(dict:userInfo) to sign up, userInfo is composed of props from CreateID and state.foodList. Push history to /sign-in/  	

**subComponent:**  
- img(food-image): Calls onClickFoodHandler(int:foodIndex) with each img's index when clicked.  
- button(confirm-button): Calls onClickConfirmHandler to sign up.  

**props:**  
- username, email, password: given from the CreateID page. (exactly, via SignUp)  
- onPostSignUp(dict:userInfo): Calls postSignUp(userInfo) to sign up.  

### **•	SignIn**  
  
**state:**  
- email: <Type: str> Email typed by user.  
- password: <Type: str> Password typed by user.  

**method:**  
- onClickSignInHandler(): Calls onPostSignIn(state.email, state.password) to try to login.  

**subComponent:**  
- input(email-input): Gets email and gives it to state.email.  
- input(password-input): Gets password and gives it to state.password.  
- button(sign-in-button): Calls onClickSignInHandler() when clicked.  
- a(sign-up-link): Pushes history to Sign-Up Page, e.g. /sign-up/.  

**props:**  
- onPostSignIn(str:email, str:password): Calls postSignIn(email, password). This requests backend to sign in.  
  
## Component

### Directory: DetailPage/  
  
### **•	OtherReview**  
  
**state:**   
- isSummary: <Type: bool> true if review content is in summary form.  

**method:**  
- onClickContentHandler(): Spread out the content to show the full content if the review content is currently in summarized form. And close the content to show the summarized form  if review content is currently in full content form.    

**subComponent:**  
- button(content): Summarized review content. Calls onClickContentHandler() when clicked.   
- reactstar(rating-star): Rating of the reviewer in star form.  
- text(rating-text): Rating of the review as a number(text).  
- text(author-name): Author name of the review.  
- text(create-time): Create time of the review.  

**props:**  
  
### **•	Keywords**  
  
**state:**    

**method:**    

**subComponent:**    
- text(keywords): Keywords cloud. This shows each keyword in size proportional to its frequency.  

**props:**    
- keywords: <Type dict>: key=(string: keyword), value=(int: frequency)  
  
### Directory: MainPage/  
  
### **•	RestaurantSummary**  
  
**state:**  

**method:**  
- onClickRestaurantHandler(): Pushes history to the selected Restaurant’s detail page. e.g. /detail/:${props.restaurantID}/  

**subComponent:**  
- img(restaurant-image): Restaurant’s most popular menu. Calls  onClickRestaurantHandler() when clicked.   
- text(restaurant-name-text): Restaurant’s name. Calls onClickRestaurantHandler() when clicked.   
- text(rating-text): Restaurant’s customized rating.  
- text(food-category-text): Restaurant’s category.  

**props:**  
- str:name  
- float:rating  
- str:imgURL  
- str:foodCategory  
- int:restaurantID  
  
userReducer  
getRestaurantDetail() diff(customized-avg 계산)  
  
  
### Directory: SideBar/  
  
### **•	MyReview**  
  
**state:**  
- content: <Type: str> My review’s content. This is initialized with props.content.  
- isEdit: <Type: bool> True if it is in editing state. Default is false.  

**method:**  
- onClickEditHandler(): change state.isEdit to True.  
- onClickEditDoneHandler(): Calls props.onPutReview(props.reviewID, state.content, new Date())  
- onClickDeleteHandler(): Makes Window.Confirm() with message "Do you want to delete this comment? Your cutomized result can be changed." If confirmed, calls props.onDeleteReview(props.reviewID).  
- onClickCancelHandler(): Change state.isEdit to False.  

**subComponent:**  
- button(review-edit-button): Calls onClickEditHandler() when clicked. After, this becomes review-edit-done button.  
- button(review-edit-done-button): Calls onClickEditDoneHandler() when clicked. After, this becomes review-edit button. If state.content is blank, this button is disabled.  
- button(review-delete-button): Calls onClickDeleteHandler() when clicked. This exists only if state.isEdit is false, else, this becomes review-cancel button.   
- button(review-cancel-button): Calls onClickCancelHandler() when clicked. This exists only if state.isEdit is true, else, this becomes review-delete button.   
- reactstar(rating-star): Shows the rating of the reviewer in star form.  
- text(rating-text): Shows number of stars.  
- text(modified-time-text):Shows the create time of the review.  
- text(content-text) Shows current review's content.
- input(content-input) Shows current review's content when modified.

**props:**  
- reviewID  
- content  
- createTime  
- onPutReview(int: reviewID, {str: content, Date: time, float: rating}): Calls putReview() with argumemts.  
- onDeleteReview(int: reviewID): Calls deleteReview() with argument.  
  
## Store  
### Directory:Reducer/  
  
### **•	restaurantReducer**  
  
**state**  
{
- restaurantSummaryList: [  
    {  
	id: int  
	name: str,   
        customizedRating: float,  
        imageURL: url,  
        foodCategory: str,  
    },],  
- restaurantDetail: {  
	id: int  
        name: str,   
        customizedRating: float,  
        imageURL: url,  
        foodCategory: str,  
	openTime: str,  
	menu: str,  
	keywords: dict(key=str:keywords, value=int:frequency),  
	ratingDifference: float   // customized - original_average  
    }  

} 

**method:**  
- getRestaurantList(str: searchWord): Get nearby restaurant’s summary information list from “/api/restaurant/search/:searchWord”.  
- getRestaurantDetail(int: restaurantID): Get restaurant’s detail information from “/api/restaurant/:id/detail”.  	

**subComponent:**  

**props:**  
  
### **•	reviewReducer**  
  
**state:**  
{  
- myReview: [  
        {  
	    id: int,  
	    content: str,  
	    rating: float,  
	    createTime: Date,  
	    authorName: str  
        }],  
- otherReview: [  
        {  
	    id: int,  
	    content: str,  
	    rating: float,  
	    createTime: Date,  
	    authorName: str  
        },]  

}  

**method:**  
- getMyReview(int: restaurantID): Get my review of this restaurant from “/api/restaurant/:restaurantID/my-review”   
- getOtherReview(int: restaurantID): Get other review of this restaurant from “/api/restaurant/:id/other-review”  
- postMyReview(int: restaurantID, float: rating, Date: createTime, int: restaurantID): Post my review with arguments e.g. “/api/restaurant/:restaurantID/my-review”   
- putReview(int: reviewID, string: content, Date: createTime): Put changed review to “/api/review/:id” If logged-in use is not the author of this review, 403 error occurs. If review that has reviewID does not exist, 404 error occurs.  
- deleteReview(int: reviewID): Delete the review from “/api/review/:id” If logged-in use is not the author of this review, 403 error occurs. If review that has reviewID does not exist, 404 error occurs.  

**subComponent:**  

**props:**  
  
### **•	userReducer**  
  
**state:**  
{  
- searchLocation: {  
	    address_name: str  
	    latitude: float  
	    longitude: float  
        },  
- foodCategory: {  
	    korean: bool,  
	    western: boo,l  
        },  
- preferenceVector: {  
	    spicy: int,  
	    greasy: int,  
        },  

}  

**method:**  
- getSignOut(): Sign out user. “/api/sign-out”  
- postSignIn(str: email, str: password): Sign in user whose info matches argument email and password. “/api/sign-in” If authenticated, pushes history to - MainPage, e.g. /main/. Else, alert ‘Incorrect email or password’.  
- postSignUp(str: name, str: email, str: password, dict: FoodList): Sign up user with arguments “/api/sign-up” If succeeds, pushes history to Sign-In Page, e.g. /sign-in/. If failed, alert ‘Sign up Failed!’.  
- getSearchLocation(): Get user’s search location in dictionary. “/api/user/search-location”  
- getFoodCategory(): Get user’s food category dictionary. “/api/user/food-category”  
- getPreferenceVector(): Get user’s preference vector in dictionary. “/api/user/preference-vector”  
- putSearchLocation(dict: searchLocation): Edit user’s search location. “/api/user/search-location”  
- putFoodCategory(dict: foodCategory): Edit user’s food category to search. “/api/user/food-category”  
- putPreferenceVector(dict: preference): Edit user’s preference vector. “/api/user/preference-vector”  
  
**subComponent:**  

**props:**  
  
# 4. Component Relations
![COMPONENT_RELATIONS](https://github.com/magnolia93/swpp-project-files-wiki/blob/main/Components_relation.jpg)  
 


## Backend Model 
![BACKEND_DESIGN](https://github.com/magnolia93/swpp-project-files-wiki/blob/main/Backend_design_2.png)  
 

## Backend Design  	
![BACKEND_TABLE_1](https://github.com/magnolia93/swpp-project-files-wiki/blob/main/Backend_design_table_1.png)
![BACKEND_TABLE_2](https://github.com/magnolia93/swpp-project-files-wiki/blob/main/Backend_design_table_2.png)
![BACKEND_TABLE_3](https://github.com/magnolia93/swpp-project-files-wiki/blob/main/Backend_design_table_3.png)

# 5. Implementation Plan  

## Frontend Plan (difficulty: 0 ~ 5)  \

|Component|Difficulties|Time|Sprints|Asignee|
|------|---|---|---|---|
|SignIn|1|1|3|박재문|
|SignUp|1|1|3|송우경|
|CreateID|3|2|3|노종택|
|CreatePreferenceVector|3|2|3|송우경|
|SideBar|3|2|3|송우경|
|MyInfoTab|4|3|2|최진우|
|LocationTab|4|3|2|박재문|
|PreferenceVectorTab|3|2|2|최진우|
|FoodCategoryTab|2|1|2|노종택|
|MainPage|2|1|2|노종택|
|DetailPage|4|3|3|노종택|
|OtherReviewList|2|1|2|최진우|
|RestaurantSummary|1|1|3|박재문|
|Keywords|3|3|3|박재문|
|OtherReview|3|3|2|최진우|
|MyReview|4|3|3|송우경|

* Dependency
- SignIn
- SignUp -> CreateID -> CreatePreferenceVector
- SideBar  
  -> MyInfoTab -> MyReivew  
  -> LocationTab  
  -> PreferenceVectorTab  
  -> FoodCategoryTab
- MainPage   
  -> RestaurantSummary
- DetailPage  
  -> OtherReviewList -> OtherReview  
  -> Keywords

We planned to implement these things for each using mock and sum up them.
We followed upper 'Component Relation' dependency

## Backend Service Plan  
![BACKEND_PLAN](https://github.com/magnolia93/swpp-project-files-wiki/blob/main/Backend_plan.png)  

We are not good at ML, so implementing two features for ML may be so hard for us now. And we need to find prior model like recommendation models, but if we can’t find appropriate model for our features, we have to design our own neural networks. So this is risky for us, if this burdens us too much, we would try at least one feature completely. 

# 6. Testing Plan  
  
## Unit testing  
 We will test our frontend and backend code immediately after implemented each unit. For the frontend, we will use React Jest and Enzyme for framework. And for the backend, we use Django therefore we will test using Django’s TestCase class.     
  
## Functional testing  
 We will do the functional testing along with the unit testing. We will use Jest and Enzyme for frontend, and Django testCase class for backend. Maybe this will done with Unit testing simultaneously.  
  
## Acceptance & Integration Testing  
 We will get help from Travis CI and Sonar Cloud to test acceptance and integration testing.  
