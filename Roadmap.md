## Initial notes

### Versions

Until _v1.0_:
- Each unpair version will include major, important changes.
- Each pair version will include minor, not too important changes but focus on fixes and stability.

Therefore, unpair versions will most probably take more time to be released.

### Roadmap legend

- _IP_: In progress. The task-related work has started.
- _TBD_: To be done. The task-related work has not started yet but will eventually.
- _WONTFIX_: Will not be done. The task will not be done in the current version.
- _DONE_: Done. Task is finished.

## v0.1 [DONE]

* [DONE] Initial, private release. Covers the most basic functionality.

## v0.2 [DONE]

* [DONE] Public release.
* [DONE] License updates.
* [DONE] README updates.
* [DONE] Small improvements.

## v0.3 [IP]

* [DONE] Reduce the number of requests and responses between server and client.
* [DONE] Code cleanup, remove unneccesary comments.
* [DONE] Remove maximum number of readers limit (in our `sem_rw` semaphore).
* [DONE] Create Wiki and entries for the Roadmap, Changelog, Future improvements and similar.
* [DONE] Remove non-essential files in the `src` directory and non-essential programs (like `keystore_elapsed` and `keystore_clear_memory`).
* [WONTFIX*] Simplify the data-structures sent between server and client.

_*: The client and server will be communicating with a text-type protocol in the near future._

## v0.4

* Improve server reaction to interruptions.
* Improve the dealing with simultaneos requests.
* Ignore non-valid requests.
* Improve current way of printing debug information.
* Improve function and variable names.
* Separate client and server files, improve file names.
* Show client elapsed-time if debug is enabled on the client.

## v0.5

* Change client and server's communication protocol to a text-type protocol.
* Vastly simplify the client and how the server deals with it (thanks to the previous point).
* Create an elemental query language (it will not differ much from the way the user communicated with the client before) and support it.
* Improve documentation for functions.
* Support sending to the client.
* Make the client and server two totally separate programs (without anything in common).

## Improvements to be done until v1.0

* Create a new client command-line tool.
* Add support for Internet sockets. Let the user choose which to use.
* Configuration files support. Include hard-coded default values.
* Make the server as concurrent as possible, focusing on performance.
* Improve the query language.
* Add support for collections.
* Support a basic type of authentication. Add support for permissions.
* Support horizontal scaling.*
* Solve persistence problem (recover data after shutdown).*

_*: Not a priority._