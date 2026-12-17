## Making durations and number literals the same

* **Owners:**
  * Darshan Chaudhary [@darshanime](https://github.com/darshanime)

* **Implementation Status:** `Implemented`

* **Related Issues and PRs:**
  * https://github.com/prometheus/proposals/issues/17
  * https://github.com/prometheus/prometheus/pull/9138
  * https://github.com/prometheus/prometheus/issues/8855
  * https://github.com/prometheus/prometheus/issues/12318

* **Other docs or links:**
  * [Original Google Doc](https://docs.google.com/document/d/1LaZfknXuuRWGtQSbULoMtclQhuLUMrdwg15wMvoBvCQ/edit)

> NOTE(bwplotka): This proposal was originally written on 2021-07-26 and migrated from the [original Google Doc](https://docs.google.com/document/d/1LaZfknXuuRWGtQSbULoMtclQhuLUMrdwg15wMvoBvCQ/edit) before we had the [unified proposal process](./0001-proposal-process.md), so it does not follow the current template. For new proposals, see [README](../README.md).

### Number literals as syntactic sugar for number of seconds

## What

As explored by Beorn [here](https://docs.google.com/document/d/1jMeDsLvDfO92Qnry_JLAXalvMRzMSB1sBr9V7LolpYM/edit#heading=h.hu91iplg9p2v), currently, we have 3 notions relating to time:

* Fixed point in time representing seconds since epoch via number literals
  * This is used in step invariant expressions `my_series @ 1706530243`
* Time interval representing seconds the time interval lasts using duration literal
  * This is used in matrix selectors `my_series[5m]`
* In some cases, a duration is represented as a number literal representing the duration (time delta) in seconds.
  * Example 1: `predict_linear(node_filesystem_free{job="node"}[1h], 4 * 3600) < 0` where `4 * 3600` describes a duration of 4h.
  * Example 2: `process_start_time_seconds - time() > 7 * 24 * 3600` where `7 * 24 * 3600` describes a duration of 1w.

This RFC proposes to remove the difference between duration literals and number literals. Wherever a duration literal is used now, you could then use a number literal instead, representing the duration in seconds. Wherever a number literal is used now, you could use a duration literal, which is then converted to the number of seconds it represents. Thus, `rate(my_counter[250ms])` could then be written as `rate(my_counter[0.25])`, and `predict_linear(node_filesystem_free{job="node"}[1h], 4 * 3600) < 0` could then be written as `predict_linear(node_filesystem_free{job="node"}[1h], 4h) < 0`.

## Why

The use of numbers literals can unlock future usecases where we allow static arithmetic or even arbitrary promql to get the timestamp required for the query. See, where we want to fetch data starting from a point in time to now. Currently, one has to generate the string representing the duration (2h15s in `my_series[2h15s]`) but later we could support `my_series[time() - start_of_week(time())]`.
See [#8855](https://github.com/prometheus/prometheus/issues/8855), [#12318](https://github.com/prometheus/prometheus/issues/12318).

Also, currently, there is a readability issue where a normal number literal is used to describe a duration, like in the `predict_linear` example above.

### Pitfalls of the current solution

Currently one cannot express a duration as a duration literal where it would be convenient (the `predict_linear` case).
Also, one cannot represent durations as number literals everywhere, which makes things like auto-generation of PromQL expressions needlessly hard because it has to generate correct duration literals instead of simply printing a number of seconds.

## Goals

* Allow number literals to be used to represent durations in seconds
* Allow duration literals to express numbers (as their length in seconds)

## Non-Goals

* Allow arbitrary static arithmetic or promql queries that return the number literal/duration literal to be used in the queries

## Specification

* The lowest possible resolution will remain ms. To this effect, if a floating point number is used for a duration, we will round it to the nearest ms.
* Matrix selectors can now take floats for duration. Eg:
  `rate(http_requests_total[5m])` => `rate(http_requests_total[300])`
* Offsets can now take floats for duration (in seconds). Eg:
  `http_requests_total offset 5m` => `http_requests_total offset 300`
* Subqueries can now take floats for duration (in seconds). Eg:
  `max_over_time(rate(req_duration_seconds_count[5m])[1h:10m])` => `max_over_time(rate(req_duration_seconds_count[300])[3600:600])`
* Any numbers can now be expressed as duration literals (even where it doesn't make sense, as we cannot know when a user intends a numerical value to be meant as a duration):
  * `predict_linear(disk_bytes[2h], 3d)`
  * `process_start_time_seconds - time() > 1w`
  * `cpu_temperature_kelvin + 4m55s` (instead of just `+ 273` for conversion into °C)

## How

Get rid of the duration token and instead just have the number token that allows an alternative syntax as a duration literal.

```yacc
duration    : DURATION
                {
                    var err error
                    $$, err = parseDuration($1.Val)
                    if err != nil {
                        yylex.(*parser).addParseErr($1.PositionRange(), err)
                    }
                }
            | number
                {
                    $$ = yylex.(*parser).parseNumberLiteral($1);
                }
            ;
```

## Future plan

* Extend the grammar and the PromQL engine to allow static arithmetic which generates the number literal. Eg: `my_series[100+100]`, `my_series[start() - 100]`
* Extend the grammar and the PromQL engine to allow arbitrary promql which generates the number literal used as a duration.
