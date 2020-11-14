The Liveticker subsystem provides tools for receiving current data about sport events. It can be used to periodically post newly scored goals or to get the current standings whenever needed.

## Register a Liveticker
To register a liveticker, the method `bot.liveticker.register(league, coro, periodic)` should be used:

* `league`: The OpenLigaDB-key of the league you want to receive (e.g. 'bl1')
* `coro`: The coroutine that should be called when the liveticker updates
* `periodic`: (Optional) Whether the coroutine should automatically be called in 15-minutes intervals during the matches. Default: True

This returns a tuple with the resulting LeagueRegistration in the first place and the CoroRegistration at the second position

## Registrations
### CoroRegistration

The CoroRegistration is the actual single registration for receiving data. It remembers the coroutine it should call in an update and the status of the last update, so it only returns goals that were not scored the last time the CoroRegistration updated. When the CoroRegistration updates, it calls the coroutine with a dict with the MatchIDs as the keys and the match_dict as the values, so the dict looks something like this:
```python
{
    [match_id]: {
        "team_home": [Str],        # Name of the home team
        "team_away": [Str],        # Name of the away team
        "score": [Tuple],          # Tuple of the current score, e.g. (1,0)
        "new_goals": [List],       # List of the goals-dicts from OpenLigaDB
        "is_finished": [Boolean],  # whether the match is finished
    },
    ...
}
```

The CoroRegistration can be updated independently via the `.update()`-function.

### LeagueRegistration
The LeagueRegistration gathers all CoroRegistration's of a specific league. Its main purpose is to control the timers for the periodic update. The time of the next execution of the timers can be obtained by the `.next_match()` function. 