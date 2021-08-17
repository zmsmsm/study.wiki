### std::signal
Sets the handler for signal sig. The signal handler can be set so that default handling will occur, signal is ignored, or a user-defined function is called.

### abort
Causes abnormal program termination unless SIGABRT is being caught by a signal handler passed to signal and the handler does not return.

### signal macro constants
SIGTERM, SIGSEGV, SIGINT, SIGILL, SIGABRT, SIGFPE


```
#include <csignal>
#include <iostream>
#include <cstdlib>
 
void signal_handler(int signal) 
{
    if (signal == SIGABRT) {
        std::cerr << "SIGABRT received\n";
    } else {
        std::cerr << "Unexpected signal " << signal << " received\n";
    }
    std::_Exit(EXIT_FAILURE);
}
 
int main()
{
    std::cout << "Start Test\n";
    // Setup handler
    auto previous_handler = std::signal(SIGABRT, signal_handler);
    if (previous_handler == SIG_ERR) {
        std::cerr << "Setup failed\n";
        return EXIT_FAILURE;
    }
 
    std::abort();  // Raise SIGABRT
    std::cout << "This code is unreachable\n";
}
```