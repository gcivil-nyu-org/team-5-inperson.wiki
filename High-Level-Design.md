# High Level Designs

##  Account Creation & Registration - User and Business

As a user, I want to create an account using my email id/phone number, username and password so that I can login to my account.

As a user, I want to be able to log into my account using my username and password.

As a user, I want the option to sign in using google or facebook accounts so that I can login in faster.

As a user, I want to answer security questions so that these can be used if I forget my password.

As a user, I want to reset my account password if I forget my password.

## Account Validation - User and Business

As a user, I want to validate my account by providing email/phone number verification

As a business, I want to validate my account by providing email verification from my business email address.

![Sequence diagram](https://user-images.githubusercontent.com/25785714/194189960-bb86c1be-4643-45f2-bac7-c56ccbc24611.png)

##  Profile Management - User & Business

As a user, I should be able to bookmark my favorite amenities.

As a user, I want to be able to edit/ update my account profile so that I can change my preferences.

![UML Interaction Profile Management](https://user-images.githubusercontent.com/25785714/194190592-b012297c-9f55-4f4b-a0e0-731959f9d0fc.png)

## Search and Browse Amenities - User

As a user, I want to search by providing my GPS location so that I can see neighboring amenities on a map and in a list.

As a user, if I do not want to provide GPS access I want to manually enter my location into the search so that I can see neighboring amenities on a map and in a list.

As a user, I want to filter on amenity types so that I only see the amenities that are relevant to me.

As a user, I want to click on an item in the list or a point on the map so that I can see the details like description and reviews.

As a user, I want to be able to click a button so that I will be redirected to Google Maps for navigation

![Use case diagram- Search   Browse](https://user-images.githubusercontent.com/25785714/194191884-b7f38e0f-71fd-4c96-86c8-134ed1947b9d.png)


## Rate and Review - User

As a user, I want to see the amenities detail page to add a rating and review for the location.

As a user, I want to see ratings and reviews so that I can quickly evaluate the amenities in my vicinity.

As a user, I want to be able to flag any user review as inappropriate.

As a user, I want to be able to report a user that does not follow the app guidelines (incorrect reviews or inappropriate behavior).

As a user, I want to modify my review or rating posted within 24hrs.

As a user, I want to delete my review or rating.

![Rate   Review](https://user-images.githubusercontent.com/25785714/194191055-d3e04acb-584b-4f80-90c8-a2d6302133bb.png)

## Review Moderation - Admin & System

As a system, I should be able to auto filter reviews on the basis of stopwords so that reviews that are found to have profanity/inappropriate words are flagged.

As an admin, I should be able to manually moderate user reviews that have been flagged by the bot.

![Review Moderation - Page 1](https://user-images.githubusercontent.com/25785714/194191221-6e25620a-0986-4027-b742-31565062b0f7.png)

## Add/Modify Amenities - User and Business

As a user, given that I am within a certain distance of the location, I want to be able to add a missing amenity so that I can expand the dataset for future users.

As a business, I want to be able to advertise my amenities so that potential customers visit my business.

As a user, I should be able to flag an amenity as temporarily or permanently unavailable.

![Dinesh Activity diagram](https://user-images.githubusercontent.com/25785714/194191303-b9f76490-ed1d-4588-878b-17742b130d37.png)

## Validate Amenities - Admin

As an admin, I should be able to validate the new amenities submitted by the user/business.

As an admin, I should be able to delete the amenities which are not verified by the submission guidelines.

As an admin, I should be able to update the business user in case new amenities don't satisfy the guidelines.

![Dinesh- Sequence diagram](https://user-images.githubusercontent.com/25785714/194191384-2c8fc265-c2ec-4a19-9e99-9eff61b7bbf9.png)

## User Management - Admin

As an admin, I want to resolve any inappropriate user reports.

As an admin, I should access the user database and modify the user's access level of the app.

![UML Interaction, User Management](https://user-images.githubusercontent.com/25785714/194191427-029cf9df-cde1-41d4-9e43-f1ad44ccc94f.png)

## Analytics Dashboard - Business

As a business, I should be able to view the usage report of my promoted amenities.

As a business, I should be able to download the different reports available.

As a business, I should receive monthly summary reports as an email.

![swimlanes-c470580d5ae44136884f9ab1c9a2ae98](https://user-images.githubusercontent.com/25785714/194191463-eff103d0-5b52-41e3-a7cd-758475e1c9f8.png)

## Help and Support - Admin, User & Business

As an admin, I want to be able to respond to user support queries.

As a user, I should be able to read the FAQs/documentation so that I can learn to use the app.

As a user, I should be able to fill the Help and Support form to submit my queries.

![swimlanes-ddd376269a439362e9de5d1c32a34761](https://user-images.githubusercontent.com/25785714/194191497-f38823da-647e-408e-acee-a9d82a2b86c1.png)
