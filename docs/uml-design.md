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

#### Relationships

1. **User - Activity Relationship:**
   - A diamond shape indicates a relationship between entities.
   - Each user can have multiple activities (`1-to-Many` relationship), as indicated by the foreign key `user_id` in the `Activity` entity.

2. **Activity - Route Relationship:**
   - Each activity can have a route linked to it (`1-to-1` relationship), as indicated by the foreign key `activity_id` in the `Route` entity.
