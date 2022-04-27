## User Entry Points

1. Redirected after application submission 
    - Motivation 1: Don't want to follow up with the app
      - We should provide clear instructions for how to check back
    - Motivation 2: Just want to confirm their application status
    - Motivation 3: Wants to create an account, confirm contact info and application status
2. Returning to the app at a later point (eg. email link, BH website, Google search) 
    - Motivation 1: Just want to confirm their application status
    - Motivation 2: Wants to confirm their application status and view/update their contact info
      - Users wanting to create an account at this stage need email verification (not implemented - currently a dead end)

## This Demo's Scope

The scope of this demo will only cover entry point 1.

## Motivation 1

Clear that they do not need to do anything more.

   - Priority info to deliver:
      - Application has been submitted!
      - To track the status of your application "click here" to crate an account 

## Motivation 2

They get to the "create account" page and realize they don't want to create an account

   - Priority info to deliver:
      -  Don't want to create an account? Click here to "quick check" your application. (this option should not be the primary focus - we want them to create an account and not get confused!)
      -  Leaving this page will not affect your application
      - If they or anyone gets to the "quick check" Note! If you just submitted your application it can take up to 5min to show up in the system (please check back etc.)
      - Contact Brown Hope fully visible 

## Motivation 3

The get to the "create account" page and follow through. They enter username, pass, and email and end up on the profile page

  - Priority info to deliver:
    - If you have just created an account please allow up to 5 mins for your info to show up in the system
      - Three options for updating displayed user info:
        1. Button for user to reload page
        2. Time delay check (auto reload) <- favored option (need AirTable load evaluation)
        3. Wait/loading screen until successful retrieval

## Motivation 4

Just submitted their application got redirected and realized they got some entered something wrong on there application

   - Priority info to deliver:
   - Need to correct or update your contact info click here
     - Intermediary info page that:
       - Explains they need to create an account to correct/update contact info
       - Explains if they are unable to create an account they can contact Brown Hope here