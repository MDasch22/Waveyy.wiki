# API Routes to DB

## Session 
Session API handles for ...
* ```GET /api/session```
   * Restore Session User 
* ```POST /api/session```
   * Login User 
* ```DELETE /api/session```
   * Delete session user 

## User 
Users API only handles for ...
* ```POST /api/user```
   * Sign up user

## Reviews 
Reviews API only handles for ...
* ```DELETE /api/reviews/:reviewId```
   * User can delete their own review based on Id

## Beaches 
Beaches API handles for ...
* ```GET /api/beaches/:beachId```
   * Getting single beach  
* ```GET /api/beaches/```
   * Getting all beaches  
* ```POST /api/beaches/```
   * Creating single beach  
* ```PUT /api/beaches/:beachId```
   * Beach update (if beach owner)
* ```DELETE /api/beaches/:beachId```
   * Deleting beach by beachId 
* ```GET /api/beaches/:beachId/reviews```
   * Getting all reviews for beach 




