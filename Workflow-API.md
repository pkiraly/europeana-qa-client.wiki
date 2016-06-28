The workflow has the following parts:

1. Measuring individual records
    1. Initializing the measuring session. The server returns a sessionId, which should be used in the whole session
    2. Measure individual records one-by-one
    3. Finishing the measuring session
2. Analyzing the records
    1. Initializing the analyzation phase
    2. Checking the current status perodically. While it is "in progress" the analyzation is running. When it returns "ready" the analyzation is done, and prepared to download.
    3. Downloading the results as a compressed package of JSON and image files.

Illustrating the workflow with the API calls:

1.i. Initializing the measuring session
```
   [client]                                         [server]
 1.   || o- /measuring-session/start  - - - - - - - -> ||
      || <- - - - - - - - - - - - - - - [sessionId] -o ||
```

1.ii. Measure individual records one-by-one
```
      ||                                               ||
 2.   || o- /[recordId].csv?sessionId=[sessionId] - -> ||
      || <- - - - - - - - - - - - - - - - - - [csv] -o ||
      || o- /[recordId].csv?sessionId=[sessionId] - -> ||
      || <- - - - - - - - - - - - - - - - - - [csv] -o ||
      || o- /[recordId].csv?sessionId=[sessionId] - -> ||
      || <- - - - - - - - - - - - - - - - - - [csv] -o ||
      ||                                               ||
```

1.iii. Finishing the measuring session
```
 3.   || o- /measuring-session/[sessionId]/stop - - -> ||
      || <- - - - - - - - - - - - - - - - "success" -o ||
```

2.i. Initializing the analyzation phase
```
 4.   || o- /analyzing-session/[sessionId]/start  - -> ||
      || <- - - - - - - - - - - - - - - - "success" -o ||
```

2.ii. Checking the current status perodically.
```
 5.   || o- /analyzing-session/[sessionId]/status - -> ||
      || <- - - - - - - - - - - - - - "in progress" -o ||
      || o- /analyzing-session/[sessionId]/status - -> ||
      || <- - - - - - - - - - - - - - - - - "ready" -o ||
```

2.iii. Downloading the results as a compressed package of JSON and image files.
```
 6.   || o- /analyzing-session/[sessionId]/retrieve -> ||
      || <- - - - - - - - - -  [compressed package] -o ||
```

