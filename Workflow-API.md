The workflow has two parts:

1. Measuring individual records
2. Analyzing the records

```
[client]                                               [server]
| 1.   | o-- /measuring-session/start ---------------> |      |
|      | <---------------------------- [sessionId] --o |      |
|      |                                               |      |
| 2.   | o-- /[recordId].csv?sessionId=[sessionId] --> |      |
|      | <---------------------------------- [csv] --o |      |
|      | o-- /[recordId].csv?sessionId=[sessionId] --> |      |
|      | <---------------------------------- [csv] --o |      |
|      | o-- /[recordId].csv?sessionId=[sessionId] --> |      |
|      | <---------------------------------- [csv] --o |      |
|      |                                               |      |
| 3.   | o-- /measuring-session/[sessionId]/stop ----> |      |
|      | <------------------------------ "success" --o |      |
|      |                                               |      |
| 4.   | o-- /analyzing-session/[sessionId]/start ---> |      |
|      | <------------------------------ "success" --o |      |
|      |                                               |      |
| 5.   | o-- /analyzing-session/[sessionId]/status --> |      |
|      | <-------------------------- "in progress" --o |      |
|      | o-- /analyzing-session/[sessionId]/status --> |      |
|      | <-------------------------------- "ready" --o |      |
|      |                                               |      |
| 6.   | o-- /analyzing-session/[sessionId]/retrieve > |      |
|      | <------------------- [compressed package] --o |      |
```