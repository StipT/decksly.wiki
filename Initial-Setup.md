## Code Generation
This project utilizes code generation. 

Even though all of the generated code should be on the repository, run the code generation to confirm you have everything you need.

`flutter pub run build_runner build`

## Environment variables
[Create your own Hearthstone API credentials](https://develop.battle.net/) and add them as environment variables.
That can be done by adding `dart-define` additional arguments when running/building/testing.

`flutter run/build/test
--dart-define=BATTLE_NET_CLIENT_ID=$BATTLE_NET_CLIENT_ID 
--dart-define=BATTLE_NET_CLIENT_SECRET=$BATTLE_NET_CLIENT_SECRET`
