# API
1. Provide an endpoint for updating a user's profile of the format www.gpf.red/profile
2. Provide an endpoint for reporting a user's profile of the format www.gpf.red/report/{id} 
3. Provide an endpoint for messaging between users of the format www.gpf.red/user/matches/{id} 
4. Provide an endpoint for updating a user's current location of the format www.gpf.red/ping
5. Provide an endpoint for liking / passing on a user of the format www.gpf.red/{like|pass}/{id}
6. The endpoint from requirement #5 should respond with a format { match : match_result } where match_result is true if they like you and false if they don't or have not yet. 


# Android 
1. Upon installing the app, the user should be provided with a "Login" screen. 
2. The "Login" screen should match the mocks provided by Hatch, including: 
..1. Two text boxes, one for a username and the other for a password, whereby a user may login to an existing account that was initially created using the "Sign Up" screen. 
..2. A button whereby a user may login using Facebook. 
..3. A button whereby the user is taken to the "Sign Up" screen. 
3. The "Sign Up" screen should match the mocks provided by Hatch including: 
..1. Three text boxes: one for a username, one for a password, one where a user must verify their password 
..2. A button labeled "Sign Up" validates the user's input and if the web API validates it, then a new fish profile is created for the user. 