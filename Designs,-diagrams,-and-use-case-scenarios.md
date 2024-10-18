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


## UI mockup designs
**Login/register screens**
![image](https://github.com/user-attachments/assets/478a7a78-90f1-4076-9c03-994e2d88c705)

**Communities page**
![image](https://github.com/user-attachments/assets/73dc7a44-c959-414c-a366-cd1069f9f958)

**Create community screen**
![image](https://github.com/user-attachments/assets/73ded546-323a-4dd7-a7cc-2d477c91768d)

**Community feed screen**
![image](https://github.com/user-attachments/assets/b9e9ec4d-3ac4-4fb4-b1e4-f90f2984edc4)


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

