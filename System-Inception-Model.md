The System Inception Model provides a high-level view of the Slide System. The model encompasses the initial requirements model, risk analysis, technology plan, security assessment, and architecture for the system.

- Slide - System Inception Model
  - Requirements Model
    - Product Users
    - Backlog
    - Use Case Diagram
  - Technology Plan
  - Risk Analysis
  - Effort Estimate
    - Nominal Effort Calculation
    - Effort Estimate
  - Initial Architecture

## Requierement Model
### Product User

| User | Description |
| ----------- | ----------- |
| User | A user is a person who can use the app to solve cool puzzles |
| Artist | An artist is a user that is able to submit videos and images for consideration into becoming puzzles in-game. |

### Backlog

| Label | User Story |
| ----------- | ----------- |
| Refresh Puzzle | As a player, I want to be able to restart the puzzle for replayability and if I get stuck. |
| See Puzzle | As a player, I want to be able to clearly see the puzzle I'm working on. |
| Solve Puzzle | As a player, I want to know that the puzzles are solvable. |
| See Hints | As a player, I want to be able to get hints when having trouble with a puzzle. |
| Save Turns | As a player, I was my turns to be saved so I can see how I did later. |
| Submit Videos | As an artist, I want to be able to submit my work. |
| Prevent Theft | As an artist, I want to know that my artwork will not be stolen. |
| Prevent Inappropiate Puzzles | As a player, I do not want to see inappropriate or stolen art. |
| See Scoreboards | As a player, I want to see my score compared to others. |
| Credit Work | As an artist, I want to have credit for work I have submitted. |
| Animate Puzzles | As a player, I want the puzzles to be animated so it is more fun. |
| Increase Difficulty | As a player, I want the puzzles to increase in difficulty as I go. |
| Daily Challenges | As a player, I want multiple game modes so I can have more fun. |
| Has Dark Mode | As a player, I want to have the choice of using a dark mode. |

### Use Case Diagram
![Use Case Diagram](https://cdn.discordapp.com/attachments/946130542846410755/956986667472928779/Screenshot_2022-03-25_134235.png)

### Technology Plan

| **Technology** | **Experience Rating** |
| ----------- | -----------: |
| **Phone Technologies** |
| iOS | None |
| Android | None |
| **AI Technology** |
| JavaScript | Moderate |
| Node | Small Scale |
| Canvas-sketch Library | Small Scale |
|**App and Web Development**|
| Java | Small Scale |
| HTML 5 | Tutorial |
| JavaScript | Moderate |
| CSS | Moderate |
| Node | Tutorial |
| SQL | None |
| Mongo | Tutorial |

### **Business Goal**

| **ID** | **Goal** | **Description** |
|-------|-------|-------|
| **BG-1** | Showcase art through software and allow people to express their creativity | Our goals for the future include giving the players an outlet to showcase their impressive artwork and show the world the true extent of human and computer artwork. |
| **BG-2** | Challenging Puzzles to help improve critical thinking | We strive to increase the critical thinking ability of all our users to give them the opportunity to challenge and strengthen their own minds. |
| **BG-3** | Engaging and Informative learning experience in Application Development | We desire to use this as an opportunity to grow our own minds in the mobile game fields to create more impressive and professional games for our users in the future. |



### Tech Risks
| ID    | Descriptions | Risk Level |
|-------|--------------|------------|
| **TR-1**  |No Experience in developing mobile apps or games.|       VH     |
| **TR-2**  |Limited experience with tools like markdown, Git, Android and Apple appliances etc.|     H       |
| **TR-3**  |Limited experience in testing and security.|     VH       |
| **TR-4**  |Denial of Service attacks due to lack of database knowledge.|     VH       |
| **TR-5**  |Buffer overflow chance due to video input allowance.|     VH       |
| **TR-6**  |Allowing user added inputs allow cross-site scripting, trojan, worm and Virus attacks.|      VH      |
| **TR-7**  |Limited time to give to the project.|      VH      |
| **TR-8**  |Will never finish the project.|      VH      |
| **TR-9**  |Due to user input, sensitive material and information can be submitted.|      VH      |
| **TR-10** |Copyright videos and images can be uploaded illegally.|      VH      |

### Tech Risk Mitigation Plan
| ID | Descriptions | Mitigation Plan |
|-----|-----|-----|
| **TR-1** | No Experience in developing mobile apps or games. | Before starting project, read up on making mobile games |
| **TR-2**  |Limited experience with tools like markdown, Git, Android and Apple appliances etc.| Research into these topics will create better app |
| **TR-3**  |Limited experience in testing and security.| Research into these topics will lessen risks |
| **TR-4**  |Denial of Service attacks due to lack of database knowledge.| Research into these topics will lessen risk |
| **TR-5**  |Buffer overflow chance due to video input allowance.| Only allow smaller videos or Gifs |
| **TR-6**  |Allowing user added inputs allow cross-site scripting, trojan, worm and Virus attacks.| Limiting amount of user input limits risk |
| **TR-7**  |Limited time to give to the project.| Use as much free time as possible for project |
| **TR-8**  |Will never finish the project.| Get as much done as possible | 
| **TR-9**  |Due to user input, sensitive material and information can be submitted.| Check submitted works manually for NSFW |
| **TR-10** |Copyright videos and images can be uploaded illegally.| Check submitted works for copyright by reverse search |


### Business Risk
|**ID**|**Risk**|**Description**|
|-----|-----|-----|
|BR-1|Criteria not met|Because this project will never be finished, the user story criteria will never be fully completed.|
|BR-2|Copyright issues for art|Because user input is allowed for adding videos, there is a chance that videos owned by a group or company can be added.|
|BR-3|Failure to work on mobile			|There is no guarantee we can put the product on any mobile devices, nor can we be certain it will ever run  on mobile devices.|
|BR-4|Funding, time and experience limitations	|As a bunch of colleges students, the lack of experience dealing with businesses, lack of financial backing and the fact that we are all limited on time mean that the |product will massively suffer.|

### Goal-Risk Analysis
![Goal-Risk Analysis 1](https://cdn.discordapp.com/attachments/946130542846410755/958800688886988840/unknown.png)
![Goal-Risk Analysis 2](https://cdn.discordapp.com/attachments/946130542846410755/958801273723949097/unknown.png)




### Effort Estimate

![Effort Estimate Pic](https://cdn.discordapp.com/attachments/946130542846410755/960590488325476412/unknown.png)

Assumptions
1. Productivity (PROD)
  * PROD estimate (7)
  * Justification: Computer Science Students with little experience
2. No code reuse anticipated so Adjusted Effort = Nominal Effort (NOP) = 71 Object Points
3. Effort Estimate in Person Months (PM)
  * Effort (PM) = 71/7 = 10.14 Person Months
4. Effort in Calendar Schedule
  * 6hours/week for each group member
  * 96 hours (24*4) per month on the project
  * 16.9 months: (160hours/PM *10.14PM)/96 hours/ month

### Architecture 
![Architecture](https://cdn.discordapp.com/attachments/946130542846410755/960594544603312271/unknown.png)