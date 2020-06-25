This feature is under development. It will be available in a future release.

The timer API allows for a periodic or singular coroutine to be scheduled based on a time distance or a calendar-oriented schedule.

Timers do not survive bot restarts.

## Timedict
The central data structure when scheduling a job coroutine is the timedict. For every time or calendar unit, it contains a list of elements. It is of the following form:
```python
{
    "year": [int],
    "month": [int],
    "monthday": [int],
    "weekday": [int],
    "hour": [hour],
    "minute": [int]
}
```

Not every value has to be set. The empty dict specifies every single minute. Its granularity ends at minutely intervals. For example,

```python
{
    "year": [2055, 2056],
    "monthday": [13],
    "weekday": [5]
}
```
specifies every Friday 13th in the years 2055 and 2056.

## The Job object
When scheduling a job, the registering function returns a Job object. It has the following attributes and methods:
* `Job.timedict` is a copy of the timedict you passed to the registering function.
* `Job.cancel()` removes the job from the schedule, effectively cancelling it.
* `Job.next_execution()` returns a datetime.datetime object specifying the next execution of the job coroutine. Returns None if there is no future execution.
* `Job.data` is an opaque value guaranteed to never be overwritten. It can be used to store arbitrary information to be used by the coroutine.

## Scheduling a job
`bot.timers.schedule(coro, timedict, repeat=True)` schedules the coroutine `coro` to be executed according to the specification in `timedict`. `coro` is expected to be a coroutine with the signature `coro(job)`. It will be called with `job` being the Job object that led to its execution.

## Helper functions
`subsystems.timers.timedict(year=[int], month=[int], monthday=[int], weekday=[int], hour=[int], minute=[int])` returns a timedict with the values you passed to it.