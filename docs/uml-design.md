# Final UML Design

After ending the development process of our project, we have come back and redesigned the UML diagrams. These diagrams are the current image of the base architecture of our project. Like our past UML designs we have developed a [new use case diagram](#new-use-case-diagram), a [new site map](#new-site-map), and a [new entity relationship diagram](#new-entity-relationship-diagram).

## New Use case Diagram

Below is the new updated use case diagram:

[[/docs/case-new.png]]

As seen the new diagram presents a current version of what is available in the project at the moment. Compared to the last diagram we had to remove the training planning since we did not have time to implement this feature, and also it was not part of the backlog.

## New Site Map

Below is the new updated sitemap diagram:

[[/docs/sitemap-new.png]]

The new sitemap reflects the current iteration of the "Forza" website, showcasing notable enhancements for efficiency compared to the previous version. We've consolidated several functionalities into a single, streamlined interface called the private dashboard, eliminating the need for separate webpages for track history, user statistics, upload view, and route viewing. Additionally, we've introduced a social aspect with a public feed feature, enabling users to view their friends' activity within the same interface. Recognizing the app's social media component, we've replaced the settings page with a profile page, offering a more fitting user experience. Furthermore, we've merged the about page with the landing page, simplifying development efforts and enhancing user navigation by consolidating both into a single, cohesive webpage.

## New Entity Relationship Diagram

[[/docs/database-new.png]]

### Entity-Relationship Diagram Explanation

#### Entities and Their Attributes

1. **User Entity**
   - **Attributes:**
     - `+UserID : int`: An integer representing the unique identifier of a user.
     - `+Username : string`: A string representing the username of the user.
     - `+Email : string`: The email address of the user.
     - `+FirstName : string`: The first name of the user.
     - `+LastName : string`: The last name of the user.
     - `+Bio : string`: A brief biography of the user.
     - `+PasswordHard : string`: The hashed and salted password of the user.

2. **Activity Entity**
   - **Attributes:**
     - `+ActivityID : int`: An integer representing the unique identifier of an activity.
     - `+ActivityType : ActivityType`: The type of activity (e.g., running, cycling).
     - `+CreateDate : Date`: The date the activity was created.
     - `+Public : Boolean`: A boolean indicating if the activity is public or private.
     - `+StartTime : DateTime`: The start time of the activity.
     - `+Duration : Float`: The duration of the activity in hours.
     - `+Distance : Float`: The distance covered in the activity in kilometers.
     - `+UserID : int`: An integer representing the user who created the activity.
     - `+GPXData : string`: GPX (GPS Exchange Format) data representing the route.

3. **Route Entity**
   - **Attributes:**
     - `+id : int`: An integer representing the unique identifier of a route.
     - `+gpx_data : string`: GPX (GPS Exchange Format) data representing the route.
     - `+activity_id : int`: An integer representing the activity to which this route is linked.

4. **Plans Entity**
   - **Attributes:**
     - `+PlanID : int`: An integer representing the unique identifier of a plan.
     - `+MonthlyPrice : Float`: The monthly price of the plan.
     - `+WeeklyActivities : int`: The number of activities allowed per week.
     - `+DisplayFreeBadge : Bool`: Whether to display a free badge or not.
     - `+FriendsAllowed : Bool`: Whether friends are allowed in this plan.

5. **Sessions Entity**
   - **Attributes:**
     - `+SessionID : int`: An integer representing the unique identifier of a session.
     - `+UserID : int`: An integer representing the user associated with the session.
     - `+Expiry : Date`: The expiration date of the session.
     - `+Client : String`: The browser the user is using.
     - `+IPAddress : String`: The IP address of the user.
     - `+CSRFToket : String`: A CSRF token to prevent CSRF attacks.

6. **FriendsList Entity**
   - **Attributes:**
     - `+UserID : int`: An integer representing the unique identifier of the user.
     - `+FriendID : int`: An integer representing the unique identifier of the user's friend.

7. **UserPlans Entity**
   - **Attributes:**
     - `+UserID : int`: An integer representing the unique identifier of the user.
     - `+PlanID : int`: An integer representing the unique identifier of the plan.

#### Relationships

1. **User - Activity Relationship:**
   - Each user can have multiple activities (`1-to-Many` relationship), as indicated by the foreign key `UserID` in the `Activities` entity.

2. **Activity - Route Relationship:**
   - Each activity can have a route linked to it (`1-to-1` relationship), as indicated by the foreign key `activity_id` in the `Route` entity.

3. **User - FriendsList Relationship:**
   - Each user can have multiple friends (`1-to-Many` relationship) through the `FriendsList` entity.

4. **User - Sessions Relationship:**
   - Each user can have multiple sessions (`1-to-Many` relationship), as indicated by the foreign key `UserID` in the `Sessions` entity.

5. **User - Plans Relationship (through UserPlans):**
   - Each user can have multiple plans (`1-to-Many` relationship) through the `UserPlans` entity.

6. **Plan - UserPlans Relationship:**
   - Each plan can be associated with multiple users (`1-to-Many` relationship) through the `UserPlans` entity.

#### Diagram Interpretation

- **Arrows:**
  - Arrows connect foreign keys to primary keys to show relationships.

- **Symbols:**
  - A diamond represents the presence of a relationship.

- **Access Modifiers:**
  - `+` means public attributes or methods that are accessible.

#### Summary

This ERD describes the relationships between a `User`, their `Activity` logs, `Route` information, plans, and sessions.

# First UML Design

During the design phase of the project the group got together and designed UML diagrams. These diagrams were used to create a base for our project and start developing from there. We developed a [use case diagram](#use-case-diagram), a [user story](#user-story), a [map of the website](#site-map), and a [entity relationship diagram](#entity-relationship-diagram).

## Use case Diagram

After undergoing research onto popular GPS tracking applications such as Strava, we were able to determine our application's functionality with a use case diagram.

[[/docs/case.png]]

As seen we have three actors, registered user, system admin, and unregistered user. The unregistered user will be very constrained with the amount of actions they can make, they will only be able to access the pricing page, the view about pagea and be able to login or register. On the other hand, the registered user will have full accessability to the application and its features (except for the view of future pricing). Finally, the system administrator will only be able to access user statistics and view future pricing (revenue).

## User Story

In order to keep focus on the user, and be able to generate a better image of a user's journey when using our application, we have decided to produce a user story.

Lily is a student currently studying at the University of Leeds. She is looking for a ways to be more active, reminiscent of her younger days when she competed for her school.
She then discovers Forza, which allows her to record her route progress and share said progress with her friends and family, holding herself accountable with respects to her
previous efforts. Her friend, Alfie, is also able to share his running routes, furthermore allowing Lily to discover new paths around Leeds to change up her daily exercise
routine.

## Site Map

We also designed a site map to help guide the development of the project. The site map outlines the structure of the website and the relationships between different pages.

[[/docs/sitemap.png]]

As seen on the site map we have divided the map into registered and non-registered users. Those users who are registered have more access to the applications feature while the unregistered have almost none.

## Entity Relationship Diagram

After deciding our application's functionality, we were then able to design the structure of its database, which can be seen below:

[[/docs/database.png]]

### Entity-Relationship Diagram Explanation

#### Entities and Their Attributes

1. **User Entity**
   - **Attributes:**
     - `+id : int`: An integer representing the unique identifier of a user.
     - `+username : string`: A string representing the username of the user.
     - `+email : string`: The email address of the user.
     - `+first_name : string`: The first name of the user.
     - `+last_name : string`: The last name of the user.
     - `+bio : string`: A brief biography of the user.
     - `+password_hard : string`: The hashed password of the user.
   - **Methods:**
     - `+set_password(self, password)`: A method to set the user's password.
     - `+check_password(self, password)`: A method to verify if a given password matches the stored password hash.

2. **Activity Entity**
   - **Attributes:**
     - `+id : int`: An integer representing the unique identifier of an activity.
     - `+activity_type : ActivityType`: The type of activity (e.g., running, cycling).
     - `+creation_date : DateTime`: The date and time the activity was created.
     - `+public : Boolean`: A boolean indicating if the activity is public or private.
     - `+start_time : DateTime`: The start time of the activity.
     - `+duration : Float`: The duration of the activity in hours.
     - `+distance : Float`: The distance covered in the activity in kilometers.
     - `+user_id : int`: An integer representing the user who created the activity.

3. **Route Entity**
   - **Attributes:**
     - `+id : int`: An integer representing the unique identifier of a route.
     - `+gpx_data : string`: GPX (GPS Exchange Format) data representing the route.
     - `+activity_id : int`: An integer representing the activity to which this route is linked.

### Relationships

1. **User - Activity Relationship:**
   - A diamond shape indicates a relationship between entities.
   - Each user can have multiple activities (`1-to-Many` relationship), as indicated by the foreign key `user_id` in the `Activity` entity.

2. **Activity - Route Relationship:**
   - Each activity can have a route linked to it (`1-to-1` relationship), as indicated by the foreign key `activity_id` in the `Route` entity.
