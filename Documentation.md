### Functions
##### DissolvePlayerScreen`(playerid, init_color, end_color, Func:response_func<i> = NO_FADE_RESPONSE)`
Used to dissolve player's screen from a color to another.
* _playerid_ - The ID of the player who will have the screen dissolved.
* _init_color_ - The start color where the dissolution begins.
* _end_color_ - The finish color where the dissolution ends.
* _Func:response_func<i> = NO_RESPONSE_ - Optional function which will be called once the dissolution ends.

```pawn
public OnPlayerConnect(playerid)
{
    DissolvePlayerScreen(playerid, 0x00000000, 0x000000FF, &Fade_OnPlayerConnect);
    return 1;
}

Fade_OnPlayerConnect(playerid)
{
    /*
        Right now player's screen is black.
        Let's dissolve it from black to blank (transparent).
        Notice we won't call any function now.
    */
    DissolvePlayerScreen(playerid, 0x000000FF, 0x00000000);
}
```

