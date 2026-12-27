# Design Twitter

## Idea in simple words

Store every user's tweets with a timestamp and store each user's followees.

For a news feed, collect the user's own tweets and every followee's tweets. Use a min heap to retain the ten highest timestamps, then output tweet IDs in reverse timestamp order.

## Steps

1. Store tweets as `{timestamp, tweetId}` pairs.
2. Store follow relationships by follower ID.
3. For `postTweet`, append a tweet with a globally increasing timestamp.
4. For `getNewsFeed`, collect the user's own tweets and all followee tweets.
5. Keep only the ten most recent in a min heap.
6. Pop the heap and reverse the result to show newest first.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Tweets
    participant Follows
    participant Heap as Min heap
    Caller->>Tweets: postTweet
    Caller->>Follows: follow or unfollow
    Caller->>Tweets: get user's tweets
    Caller->>Follows: get followees
    loop For each recent tweet
        Heap->>Heap: insert timestamp and tweet ID
        alt Heap size exceeds 10
            Heap->>Heap: remove oldest
        end
    end
    Heap-->>Caller: pop, then reverse newest first
```

## Complexity

- `postTweet`: `O(1)`
- `getNewsFeed`: `O(f * t log 10)`, where `f` is followees and `t` is tweets per user
- `follow` / `unfollow`: `O(log f)`
- Space: `O(T + F)`

