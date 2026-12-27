# Intervals

## Standard merge template

```cpp
sort(intervals.begin(), intervals.end());
for (auto interval : intervals) {
    if (answer.empty() || interval[0] > answer.back()[1]) {
        answer.push_back(interval);
    } else {
        answer.back()[1] = max(answer.back()[1], interval[1]);
    }
}
```

## Recognition

- Merge intervals.
- Insert interval.
- Remove or count overlaps.
- Meeting rooms.
- Minimum meeting rooms.

## Critical points

- Touching intervals overlap only if the problem defines them that way.
- Sort by start for merge and insertion.
- To find minimum rooms, sort starts and ends separately or use an end heap.
- Greedy interval scheduling: sort by end time.
- Remove earliest-finishing interval in activity-selection problems.

**Common bugs:**

- Checking only `start < previousEnd` and ignoring endpoint closure.
- Updating the wrong interval boundary.
- Sorting by the wrong value for greedy scheduling.
