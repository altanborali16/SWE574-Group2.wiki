## High-level system design

### Use-case diagram
![use-case-diagram](https://github.com/user-attachments/assets/48722c34-aceb-4b21-8b8a-d9194022cbbc)


## Use-case scenarios and activity diagrams

**Use-case Scenario #0: Login and Registration: Activity Diagram**  
![SWE574_activity-diagrams-User scenario 0](https://github.com/user-attachments/assets/6dfbcfdc-9867-4350-87f9-52241d65583d)


**Use-case Scenario #1: Community Creation**

**USER**: Yana, Community Enthusiast  
**ROLE**: A user who wants to create a community for book lovers.

**PRE-CONDITION**: User logged in with valid credentials.

**ACTIONS (Completed)**:  
1. Yana clicks the "Create Community" button on the left-side menu.
2. She is directed to the community creation form where she fills in the "Community Name" as "Book Lovers Unite".
3. She writes a description in a markdown editor and checks the "Private" box.
4. She clicks "Create Community" at the bottom of the form.

**SYSTEM RESPONSE**:  
- After clicking "Create Community," a loading spinner appears next to the button. 
- Once the creation is successful, a green notification banner appears at the top of the page: "Community 'Book Lovers Unite' created successfully."
- The system redirects Yana to the new community’s homepage.

**ACCEPTANCE CRITERIA**:  
- Community is created successfully, and Yana is designated as the owner of the community. 
- The community is listed in her "Joined Communities" list, and the UI updates to show the "Invite Members" and "Manage Community" options available for owners.

**Use-case Scenario #1: Community Creation: Activity Diagram**
![SWE574_activity-diagrams-User scenario 1](https://github.com/user-attachments/assets/979c9451-caa9-4831-94e0-2bd712bb03a0)

**Use-case Scenario #2: Creation of Community Post Template**
  
**USER**: Mehmet, Community Owner  
**ROLE**: Mehmet wants to create a post template for his cooking community.

**PRE-CONDITION**: Mehmet is logged in and owns the "Cooking Tips" community.

**ACTIONS (Completed)**:  
1. Mehmet navigates to the "Cooking Tips" community.
2. He clicks on the "New Post Template" button, located at the top-right of the community post feed.
3. A modal window opens where he selects the “Field Name”, “Field Type”, and “Required” parameters for the template from the menu, and names the template.
4. Mehmet clicks the "Create Post Template" button.
5. The template becomes available for all other users subscribed to this community, alongside the default post template.

**SYSTEM RESPONSE**:  
- A success message “Your post template has been successfully submitted” pops up, with a confirmation tick.

**ACCEPTANCE CRITERIA**:  
- The new post template is successfully created and can be selected by that community’s members.

**Use-case Scenario #2: Creation of Community Post Template: Activity Diagram**
![SWE574_activity-diagrams-User scenario 2](https://github.com/user-attachments/assets/5b5d41e9-09cf-413d-b628-4816cb657497)


**Use-case Scenario #3: Joining a Public Community**
  
**USER**: Ahmet, Avid Reader  
**ROLE**: Ahmet wants to join a public community for movie discussions.

**PRE-CONDITION**: Ahmet is logged in.

**ACTIONS (Completed)**:  
1. Ahmet clicks on "All Communities" in the navigation menu.
2. He sees a list of public communities displayed as cards, and selects the "Movie Buffs" community by clicking "Join" on its card.

**SYSTEM RESPONSE**:  
- The button changes to "Joined" with a green checkmark.
- A small notification appears in the bottom-right corner: "You have successfully joined 'Movie Buffs' community."
- The community is added to Ahmet’s "Joined Communities" list on his homepage.

**ACCEPTANCE CRITERIA**:  
- Ahmet is automatically a member of the "Movie Buffs" community, and its posts are now visible in his feed.

**Use-case Scenario #4: Joining a Private Community**

**USER**: Elif, Private Community Seeker  
**ROLE**: Elif wants to join a private community for tech enthusiasts.

**PRE-CONDITION**: Elif is logged in.

**ACTIONS (Completed)**:  
1. Elif clicks on "All Communities" and finds the "Tech Enthusiasts" private community.
2. She clicks "Join" on the community’s card.
3. Later, Elif receives a notification that her request has been approved.
4. She navigates to "My Invitations" and clicks "Accept" on the invitation.

**SYSTEM RESPONSE**:  
- After clicking "Join", a message is displayed: "Request sent to the community owner."
- Once she accepts the invitation, a confirmation message says: "You have successfully joined 'Tech Enthusiasts'."

**ACCEPTANCE CRITERIA**:  
- Elif becomes a member of the "Tech Enthusiasts" community, and its posts become visible in her feed. She sees the community listed in her "Joined Communities".

**Use-case Scenarios #3 and #4: Joining a Public/Private Community: Activity Diagram**
![SWE574_activity-diagrams-User scenario 3   4](https://github.com/user-attachments/assets/8c31b468-04c4-438f-859c-d92e5ac975bc)


**Use-case Scenario #5: Kicking a Member Out**  
**USER**: Ali, Moderator  
**ROLE**: Ali wants to remove an inactive user from his community.

**PRE-CONDITION**: Ali is a moderator in the "Fitness Freaks" community.

**ACTIONS (Completed)**:  
1. Ali navigates to the "Members" tab in the community management panel.
2. He clicks the dropdown menu next to an inactive member’s name and selects "Kick out member."

**SYSTEM RESPONSE**:  
- The member’s name disappears from the list.

**ACCEPTANCE CRITERIA**:  
- The inactive user is removed from the community, and the list updates without the removed member.

**Use-case Scenario #5: Kicking a Member Out: Activity Diagram**
![SWE574_activity-diagrams-User scenario 5](https://github.com/user-attachments/assets/dd6d1c0c-6f68-435d-b633-e8692887c857)

**Use-case Scenario #6: Editing a Profile**  
**USER**: Zeynep, Social Network User  
**ROLE**: Zeynep wants to update her profile picture.

**PRE-CONDITION**: Zeynep is logged in.

**ACTIONS (Completed)**:  
1. Zeynep clicks on her profile icon and selects "Edit Profile" from the dropdown menu.
2. She clicks the "Upload Profile Picture" button and selects a new image.
3. She clicks "Save Changes."

**SYSTEM RESPONSE**:  
- After saving, the page reloads with the updated profile picture.
- A message appears: "Profile updated successfully."
- The new profile picture is immediately displayed in the navigation bar.

**ACCEPTANCE CRITERIA**:  
- Zeynep's profile picture is updated successfully and visible across the platform.

**Use-case Scenario #6: Editing a Profile: Activity Diagram**
![SWE574_activity-diagrams-User Scenario-6](https://github.com/user-attachments/assets/309d0ee9-da25-4ccb-b51c-719591d8900b)


**Usecase Scenario #7: Advanced Search in Communities**  
**USER**: Can, Researcher  
**ROLE**: Can wants to find specific posts related to data science in various communities.

**PRE-CONDITION**: Can is logged in.

**ACTIONS (Not Completed)**:  
1. Can clicks on the "Search" icon in the top navigation bar and selects "Advanced Search".
2. He types "Data Science" in the search bar and selects and types relevant filters (e.g., communities, posts, authors).
3. He selects “Science and Technology” label and he selects the date interval
3. Can clicks "Search."

**SYSTEM RESPONSE**:  
- The system should display a loading spinner.
- Search results should be displayed in a list format, showing titles and excerpts from matching posts or communities.

**ACCEPTANCE CRITERIA**:  
= All posts and communities related to "Data Science" are retrieved and displayed in an organized list.

**Usecase Scenario #7: Advanced Search in Communities: Activity Diagram** 
![SWE574_activity-diagrams-User Scenario-7](https://github.com/user-attachments/assets/0a0c382a-d4b4-4a04-ad54-fee5d866a191)


**Usecase Scenario #8: Creating a Post Using a Template**
**USER**: Ali, Community Member
**ROLE**: Ali wants to create a post by using a post template in the community.

**PRE-CONDITION**: Ali is an active user and logged in.

**ACTIONS (Completed) **:
-Ali navigates to the community he is a part of.
-He clicks on the "New Post" button located at the top-right of the community feed.
-A modal window opens where Ali selects a pre-defined post template from the dropdown menu.
-He fills out the necessary fields in the template (e.g., Title: “Top 10 Hiking Tips,” Content: “Always carry a map, stay hydrated...").
-Ali clicks the "Submit Post" button.

**SYSTEM RESPONSE**:
-After submission, a loading spinner appears on the "Submit Post" button.
-A success notification pops up: "Your post has been successfully submitted."
-The community feed refreshes, and Ali’s post appears at the top of the feed in the format defined by the template.
**ACCEPTANCE CRITERIA**:
-Ali’s post is successfully created and follows the selected post template.
-The post is visible at the top of the community feed, and other members can interact with it (e.g., upvote, comment).

**Usecase Scenario #8: Creating a Post Using a Template: Activity Diagram**
![SWE574_activity-diagrams-User Scenario-8](https://github.com/user-attachments/assets/c4c25c4d-a562-4c8c-8eb3-256c3a6d2997)


**Usecase Scenario #9: Upvoting a Post**  
**USER**: Selin, Active Member  
**ROLE**: Selin wants to upvote a post she likes in the "Music Lovers" community.

**PRE-CONDITION**: Selin is logged in and is a member of the community.

**ACTIONS (Completed)**:  
1. Selin reads a post in the community.
2. She clicks the upvote arrow next to the post.

**SYSTEM RESPONSE**:  
- After clicking, the upvote arrow changes color (e.g., blue), indicating the vote has been registered.
- The vote count next to the arrow increases by one.

**ACCEPTANCE CRITERIA**:  
- The post’s upvote count increases by one, and Selin’s vote is registered.

**Usecase Scenario #9: Upvoting a Post: Activity Diagram**  
![SWE574_activity-diagrams-User Scenario-9](https://github.com/user-attachments/assets/db937655-9d66-44ca-a5fc-c6d819411927)


**Usecase Scenario #10: Archiving Communities**  
**USER**: Esen, Community Owner
**ROLE**: Esen wants to archive  her community.

**PRE-CONDITION**: Esen is Moderator and logged in.

**ACTIONS (Completed)**:
-Esen navigates to the "Manage Community" section of her community.
-She clicks on the "Settings" tab within the management panel.
-Esen scrolls down to find the "Archive Community" option and clicks it.
-A confirmation modal pops up, asking: "Are you sure you want to archive this community?"
-Esen clicks the "Confirm" button.

**SYSTEM RESPONSE**:
-After confirming, a loading spinner briefly appears on the "Confirm" button.
-A green notification banner appears: "Community 'Tech Innovators' has been successfully archived."
-The community becomes read-only, and a lock icon appears next to its name in the community list.
-All posts and content remain visible but no further interactions (e.g., posts, comments, reactions) are allowed.

**ACCEPTANCE CRITERIA**:
-The community is successfully archived and becomes read-only for all users, including members and administrators.
-The community remains visible and searchable depending on its privacy settings (public or private).

**Usecase Scenario #10: Archiving Communities: Activity Diagram**  
![SWE574_activity-diagrams-User Scenario-10](https://github.com/user-attachments/assets/ff03fe14-c174-4af9-a69e-0d6db27ed14b)

## Event Flow Diagrams

![EventFlow-login-register](https://github.com/user-attachments/assets/21587394-5625-4ae8-9307-9939d994eb99)

![EventFlow-create post](https://github.com/user-attachments/assets/aa6105cc-781a-46c3-8a48-5098c6c717af)

![EventFlow-create template](https://github.com/user-attachments/assets/27b006db-6e28-42b1-bc1c-d078817e9b78)

![EventFlow-edit community](https://github.com/user-attachments/assets/873e7091-4c07-4890-ae52-97459b0be47c)

![EventFlow-Remove member](https://github.com/user-attachments/assets/2f353ed9-1130-4165-8ee5-7d96a7045b5f)

![EventFlow-advance search new](https://github.com/user-attachments/assets/c0e711df-74f5-4651-a996-d37f06c8cd21)

![EventFlow-Like   Dislike Post](https://github.com/user-attachments/assets/e8c58441-fa47-4cfe-8eaf-b745fd5e8723)

![EventFlow-See who Like   Dislike Post](https://github.com/user-attachments/assets/5322ff6d-cbaf-4b5f-918f-4fa0817424ab)

![EventFlow-Comment on Post   Comment](https://github.com/user-attachments/assets/d0c5b6ed-021f-4fc2-92f1-a40cea9dd180)

![EventFlow-Archiving Community](https://github.com/user-attachments/assets/99a3e367-8d4e-4028-951a-ec1d04b00ea3)

![EventFlow-Assign Moderator](https://github.com/user-attachments/assets/da248104-0af6-4930-a3fe-3088e363c65b)

![EventFlow-create community](https://github.com/user-attachments/assets/6305548a-593d-494b-9b9e-195439b0e7ae)

![EventFlow-community membership](https://github.com/user-attachments/assets/8b80e095-7af8-4bba-9378-0afaaa9b379e)

![EventFlow-create user profile](https://github.com/user-attachments/assets/5c0a79c5-b498-4af2-b11c-fc8052373542)

## Recommendation service backend design
![image](https://github.com/user-attachments/assets/fa21bed9-df51-4a27-bd03-f200c25c8156)

1. Tag-Based Similarity Matching  
Description: Communities with overlapping tags can be considered similar. The recommendation system will suggest communities that share common tags with the ones the user has already joined.  
How it works:  
When a user joins a community, look for other communities that have common tags with that community.  
The more tags two communities share, the higher the recommendation score.  
2. Steps to Implement  
a. Tag Assignment to Communities  
Each community will have predefined tags that represent their focus areas (e.g., #basketball, #sport, #highlights).  
Ensure that each community has a set of relevant tags and allow the community creators to define these tags when setting up the community.  
b. Storing Tag Data  
Database Structure:
Store community information along with their associated tags in a database table (e.g., Communities and CommunityTags).  
Example structure:  
Communities Table: CommunityID, CommunityName  
CommunityTags Table: CommunityID, Tag  
You will also need a table that tracks user membership in communities:  
UserCommunities Table: UserID, CommunityID  
c. Tag-Based Recommendation Algorithm  
Similarity Calculation:  
When a user joins a community, retrieve all the tags for that community.  
Query the database for other communities that share one or more of these tags.  
Calculate a similarity score based on the number of common tags.  
Example similarity score formula:  
similarity score = Number of common tags / Total tags in both communities  

Recommendation Process:  
When a user joins or interacts with a community (e.g., BasketballLovers), retrieve the tags of the joined community (#basketball, #sport, #highlights).  
Find other communities that have one or more of these tags (e.g., FootballFans has #sport, #football, #discussion).  
Rank these communities by the number of matching tags and suggest the ones with the highest similarity score.  

## Badge system: backend design  

![image](https://github.com/user-attachments/assets/da67f8f3-2069-45af-a33e-7461b5132a16)


## UI mockup designs

**Login/register screens**
![image](https://github.com/user-attachments/assets/478a7a78-90f1-4076-9c03-994e2d88c705)


**Home feed screen**
![image](https://github.com/user-attachments/assets/a234e455-9a9c-43e4-ad60-7e0c1a51947a)


**My feed screen**
![image](https://github.com/user-attachments/assets/93e046a3-4dd3-422e-9be5-00c360f6ad90)


**Communities page**
![image](https://github.com/user-attachments/assets/ea4cf94a-2a6d-4230-ba4f-7e2e94df1c72)


**Community screen**
![image](https://github.com/user-attachments/assets/9c26393c-1e77-4592-962d-ae6713fd9a4b)


**Create community screen**
![image](https://github.com/user-attachments/assets/b85ed577-7234-417a-aebd-a050db60f464)

New version, with user-specific badges
![image](https://github.com/user-attachments/assets/4000ae1a-3552-4e65-aa5c-ab2ffd0623f0)


**Create template screen**
![image](https://github.com/user-attachments/assets/5d2d8087-bf66-4711-83ad-9d66d46cb49a)


**Create post screen**
![image](https://github.com/user-attachments/assets/9f38f8fd-4f09-4009-bbaf-fd0d8a49f31a)

**Comments & Comments in comments screen**
![image](https://github.com/user-attachments/assets/92d3cec2-8e33-4a77-bd30-d590c73b1703)

**Users who liked a post screen**
![image](https://github.com/user-attachments/assets/e9fc3cf7-51af-4c51-aaef-4983dc1d1cc4)

**Advcanced search screen**
![image](https://github.com/user-attachments/assets/5f1b9aec-d077-4dcc-8eb1-6967ac2c4708)



## Proof of concept login page written with React, for serving both web and mobile clients
**The webpage in a desktop browser:**
![image](https://github.com/user-attachments/assets/dd64a331-9775-49b1-be41-8cf4987e60b4)

**A download button creates an app on desktop show below :**
![image](https://github.com/user-attachments/assets/aaa6a21b-e761-4b65-913f-15fea5e32558)

**And a desktop shortcut:**
![image](https://github.com/user-attachments/assets/99ee3348-7225-4a6f-8f47-25bcd5ae876a)

**The webpage in a mobile browser : **
![image](https://github.com/user-attachments/assets/a81e6218-1d0c-4596-937c-b985b901d871)

**Downloaded to main screen (see React shortcut):**
![image](https://github.com/user-attachments/assets/8bbc56f4-4333-4002-afdf-9bd2412fe260)

**Presentation to user on a mobile client (notice the absence of a URL):**
![image](https://github.com/user-attachments/assets/7bdddbed-08f7-4d50-b4f6-c89895cd1084)

