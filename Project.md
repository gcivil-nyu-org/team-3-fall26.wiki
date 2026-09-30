# High Level Analysis

## High-Level Context Diagram

<p align="center">
  <img width="60%" alt="HealthyFoodsNYC-ContextDiagram" src="https://github.com/user-attachments/assets/e8f58bd3-07e3-4d47-ae16-120bbb8afb5e" />
  <img width="100%" alt="HealthyFoodsNYC-ContextDiagram2" src="https://github.com/user-attachments/assets/96c00ed1-49e6-489c-b70b-28cfc103877f" />
</p>

## User Personas

### Customer

Customers are the primary users of HealthyFoodsNYC. They use the platform to discover healthy food options across New York City, including restaurants, farmers markets, grocery stores, and other healthy food locations.

Customers may include:

- Health-conscious consumers / gymgoers
- People with dietary or health restrictions
- Budget-conscious healthy eaters
- Busy students or young professionals
- Community food enthusiasts

Customers can register and manage an account, search and browse food locations, view relevant health and inspection information, leave reviews and ratings, and receive personalized recommendations based on their preferences and current situation.

### Administrator

Administrators manage users and platform content on HealthyFoodsNYC.

Administrators are responsible for:

- User management
- User authentication
- Moderating reviews

Administrators can view and search registered users, review account details, disable accounts when necessary, and remove inappropriate reviews or other problematic content.

## Epics

### Upload Profile Information - Customer

Customers can provide fixed and variable information that can be used to improve personalized recommendations.

- As a customer, I want to give my likes and dislikes (fixed user inputs) so that the recommendations I get are good.
- As a customer, I want to input my mood and activity (variable user inputs) so that the recommendations I get are good.
- As a customer, I want to integrate my Google Calendar with the platform (variable user inputs), so that I have time to attend open stores.

### Register & Manage Account — Customer

Customers can register for HealthyFoodsNYC and manage their account and personal information.

- As a customer, I want to register my account so I can have access to this webservice.
- As a customer, I want to be able to edit my personal information (name, picture), so that other people can know that I am a real person.
- As a customer, I want to be able to add my contact information, so that the webservice can contact me on password resets, promotions, and other concerns.

### Post Reviews (Photos, Comments & Ratings) — Customer

Customers can contribute information about their experiences at restaurants and other food locations.

- As a customer, I want to write comments to restaurant profiles I have been to, so that other customers can see what my experience was.
- As a customer, I want to be able to write comments under other comments, so that I can discuss with other users.
- As a customer, I want to add ratings to restaurants I have been to, so that other customers can see what my experience was.

### Search and Browse for Restaurants/Farmers Markets/Grocery Stores — Customer

Customers can search for healthy food locations throughout New York City and narrow their results according to their needs.

- As a user, I want to view a list of restaurants from the available NYC datasets so that I can discover healthy places to eat.
- As a user, I want to view relevant information about a restaurant so that I can decide whether it meets my needs.
- As a health-conscious user, I want to see available NYC restaurant health and inspection information so that I can consider food safety when choosing where to eat.
- As a user with dietary restrictions, I want to search restaurants as per my dietary requirements, so that I don't have to check each menu individually.
- As a student, I want to filter restaurants based on location, pricing, etc., so that I can quickly narrow down options that fit my budget and are close to get to between classes.
- As a user, I want to sort restaurants using available data so that I can compare my options more easily.
- As a user, I want restaurant dataset locations displayed on a map so that I can understand which options are near my desired location.

### Get Personalized Recommendations — Customer

HealthyFoodsNYC provides personalized recommendations to help customers quickly decide where they should eat or shop.

- As a customer, I want to be able to see what restaurants I should eat at today, so that I can meet my goals.
- As a customer, I want to be able to scroll through a short list so I can view options quickly and easily.

### Set Recommendation Preferences — Customer

Customers can provide fixed and variable information that can be used to improve personalized recommendations.

- As a customer, I want to give my likes and dislikes (fixed user inputs) so that the recommendations I get are good.
- As a customer, I want to input my mood and activity (variable user inputs) so that the recommendations I get are good.
- As a customer, I want to integrate my Google Calendar with the platform (variable user inputs), so that I have time to attend open stores.
- As a user, I want the app to send me notifications for great deals or offers in nearby stores by accessing my location, so that I don't miss time-sensitive offers I'd only find by checking manually.

### User Management — Administrator

Administrators can manage registered users of the HealthyFoodsNYC platform.

- As an administrator, I want to view a list of registered users so that I can manage users of the HealthyFoodsNYC platform.
- As an administrator, I want to search for a user so that I can quickly locate a specific account.
- As an administrator, I want to view a user's account details so that I can review their account and activity when necessary.
- As an administrator, I want to disable a user account so that users who violate platform rules can be prevented from accessing the application.

### User Authentication — Administrator

Administrative functionality is restricted to authorized administrator accounts.

- As an administrator, I want administrative functionality restricted to authorized administrator accounts, so that sensitive user data and platform settings are protected from accidental or malicious changes.

### Moderate Reviews — Administrator

Administrators can monitor reviews submitted by users and take action on inappropriate content.

- As an administrator, I want to view reviews submitted by users — with reported reviews flagged and grouped separately — so that I can monitor platform content and prioritize items other users have already flagged as problematic.
- As an administrator, I want to remove inappropriate reviews, so that the platform maintains useful community content.