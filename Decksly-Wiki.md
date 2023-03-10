# Initial Setup

## Code Generation
This project utilizes code generation. 

Even though all of the generated code should be on the repository, run the code generation to confirm you have everything you need.

`flutter pub run build_runner build`

## Environment variables
[Create your own Hearthstone API credentials](https://develop.battle.net/) and add them to the `.env` file. 
* Locate the file `./assets/env/.env.example`
* Rename it to ".env"
* Replace the placeholder text with your own generated clientID and clientSecret
