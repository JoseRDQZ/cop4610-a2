Name: Jose Rodriguez  
Panther ID (PID): 6492614  
Section: COP 4610 U02  
FIU Email: jrodr1621@fiu.edu  

Assignment: COP 4610 - Assignment 2  
Title: Multi-Threaded TCP Shell Server and Client  

Implementation Description:
This project implements a multi-threaded TCP client–server application that supports concurrent client connections and remote shell command execution. Each client connection is handled by a dedicated thread, and every command runs in a separate child process with a strict 3-second timeout.

- **Server (server.c)**  
  - Accepts multiple concurrent client connections on `127.0.0.1:8888`.  
  - Each client is handled by a separate `pthread` thread.  
  - For each received command, a child process is forked and executes the command via `/bin/bash -c`.  
  - Standard output and errors are redirected to a temporary file named `/tmp/shell_output_<PID>.txt`.  
  - Implements a 3-second execution timeout using `sleep()` and `waitpid(WNOHANG)`.  
  - Responds to `HELP` and `EXIT` with formatted messages ending in `<END_OF_RESPONSE>`.  
  - Handles signals:  
    - `SIGINT` for graceful server shutdown (closes sockets, removes temp files).  
    - `SIGPIPE` ignored for stability during broken connections.

- **Client (client.c)**  
  - Connects to the server at `127.0.0.1:8888`.  
  - Reads user input and sends commands to the server.  
  - Displays server responses, detecting `<END_OF_RESPONSE>` to determine completion.  
  - Handles `EXIT` command and `SIGINT` to terminate gracefully.

Error Handling:
- All system calls (socket, bind, listen, accept, send, recv, fork, waitpid) are checked for errors.  
- Invalid commands or exceeded timeouts return clear error messages to the client.  
- Proper cleanup on disconnects and signal interrupts prevents resource leaks.

Testing:
- Verified using `./server` and multiple `./client` instances concurrently.  
- Tested all commands: `ls`, `pwd`, `date`, `echo`, `sleep 5` (timeout test), `HELP`, and `EXIT`.  
- Confirmed outputs match instructor-provided format with `<END_OF_RESPONSE>` markers.  
- Autograders (`autograder_socket.sh` and `batchgrader_socket.sh`) executed successfully with no compilation or runtime errors on Ocelot.

Lecture Examples Adapted:
- **Sockets**: Applied patterns from Module 2 (socket(), bind(), listen(), accept()).  
- **Threads**: Used pthread examples for concurrent handling from lecture slides.  
- **Process Control**: Adapted `fork()`, `exec()`, `waitpid()`, and signal-handling examples from in-class demos.  
- **I/O Redirection**: Used `dup2()` and temporary files for controlled command output collection.

Compilation:
```
gcc -std=c17 -Wall -Wextra -Werror -O0 -g -lpthread -I../Framework server.c -o server
gcc -std=c17 -Wall -Wextra -Werror -O0 -g -lpthread -I../Framework client.c -o client
```

Execution:
1. In one terminal: `./server`
2. In another terminal: `./client`
3. Test commands: `HELP`, `ls`, `pwd`, `date`, `sleep 5`, `EXIT`

Submission Files:
```
server.c
client.c
README.txt
```

End of README
