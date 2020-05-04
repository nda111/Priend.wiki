# April 6th, 2020
## Agenda1: Decide what to make
### 1. Topic
- [ ] Travel scheduler
- [ ] ~~Diary~~
- [x] Companion animal managing app
- [ ] Auto translation chatting
- [ ] Bluetooth mouse expand

### 2. Outline of Project
- Member system
- Health care (Weight, Photo, etc.)
- Common sense about animals
- Event notification (birthday, etc.)
- Community for companions
- - [ ] Only cat
- - [x] All companion animals
- Mark animal hospital on map

### 3. Name on application
- [ ] Cat + Weight = Caight
- [x] Pet + Friend = Priend
- [ ] ~Pet + With = Pith~~

## Agenda2: Overall project schedule
### 1. Overall schedule
- Week 1:2 : Brainstorm
- Week  :3 : Design app behavior, visual
- Week 4:6 : Separate features
- Week 7:9 : Debug, upload

### 2. Roles before proposal presentation
| Git wiki  | PPT       | Presentation |
| :-------- | :-------- | :----------- |
| 지안, 근혁 | 해원, 소영 | 근혁         |

<br>

# April 10th, 2020
## Agenda: Organize info of Proposal PPT, GitHub wiki page
### 1. Project Name
> Pet + Friend = Priend

### 2. Project Description
> Mobile application for well-being of companion animal their companion.

### 3. Expecting User
> People living with companion animal(s)

### 4. Contents
- Childcare Handbook (with calendar in it)
> Put image <br>
> Vaccination report <br>
> Record condition as video or picture <br>
- Chart of Weight
> Show their weight changes in a chart form.
- Community System
> Community for sharing information of companion animals.
- Mark animal hospital around user
> Let you know what animal hospital around you.

### 5. Key Features
- Childcare handbook
- Database system
- Android programming

### 6. Technology for Implementation
#### Back-end
- PostgreSQL with **SQL**
- ASP.NET Core with **C#**
#### Front-end
- Android with Java
- CSHTML
- HTML
- CSS
- JavaScript
#### Tools
- Visual Studio
- Android Studio
- Adobe Illustrator for design
#### Additionals
- GPS
- Optical sensor

### 7. Roles
| 한지안        | 박해원 | 유근혁    | 이소영        |
| :------------ | :----- | :-------  | :------------ |
| Calendar      | Map    | Community | Account       |
| App setting   | GUI    | DB        | App settings  |
| Wiki          | PPT    | Wiki      | PPT           |
| Server design | Server | Server    | Server design |

<br>

# April 13th, 2020
## Agenda: Schedule detail process
### 1. Timeline
| From.       | To.        | Do.                                            |
| ----------- | ---------- | :--------------------------------------------- |
|             | April 3rd  | Form a team                                    |
| April 4th   | April 13th | Established topic, detail, schedule            |
| April 14th  | April 20th | Design architecture                            |
| April 21st  | April 23rd | Design GUI, database(for architecture)         |
| April 24th  | April 30th | Design components, database(for components)    |
|             | April 27th | Prososal presentation                          |
|             | May 1st    | Conform architecture, DB, interface, component |
| May 4th     | June 10th  | Implementation, unit test                      |
| June 11th   | June 27th  | Alpha test                                     |
| June 28th   | July 2nd   | Redundant 5d                                   |
|             | July 3rd   | Final presentation                             |

<br>

# April 15th, 2020
## Agenda: Changing Contents, Key features
### 1. Changed Contents
> Weight graph
- Entering Weight
- Visualize weight change graph

> Community
- Free bulletin boards, information only, used markets, cat bulletin boards, dog bulletin boards, etc.

### 2. Changed Features
> Pet Diary
- You can easily manage your pet's health and schedule with a diary.
> Weight Graph
- You can see the weight change of a pet at a glance.
> Community
- You can communicate with other pets and gain common sense related to pets.
> Map
- You can see information about nearby animal hospitals at a glance.

<br>

# May 4th, 2020
## Agenda: Conform interface/component, Division of development role
### 1. Conform interface/component

#### MAP
- Class View
- Class Hospital

#### Calendar
- abstract class MemoBase
- class TextMemo extends MemoBase
- class ImageMemo extends MemoBase
- class WeightCommitionForm extends Form

#### Community
- class BoardGroup
- class Board
- class Post
- class Comment

#### Registration
- class Animal Registration
- class Password Matching 
- class Group Registration 
- class Joining 

#### Home
- class Static animal listings
- class Home and Weight Control

<br>

### 2. Division of development role
| 한지안  유근혁     | 박해원 이소영   |
| :---------------- | :--------------|
| Community         |      Home      |
| Calendar          |      Map       |
| Login & Register  |     Settings   |
