### Functions
##### DissolvePlayerScreen`(playerid, init_color, end_color, Func:response_func<i> = NO_FADE_RESPONSE)`
Used to dissolve player's screen from a color to another.
* _playerid_
* _init_color_
* _end_color_
* _Func:response_func<i> = NO_FADE_RESPONSE_

```pawn
public OnPlayerConnect(playerid)
{
    DissolvePlayerScreen(playerid, 0x00000000, 0x000000FF, &Fade_OnPlayerConnect);
    return 1;
}

Fade_OnPlayerConnect(playerid)
{
    // Right now player's screen is black. Let's dissolve it from black to blank (transparent):
    DissolvePlayerScreen(playerid, 0x000000FF, 0x00000000);
}
```

