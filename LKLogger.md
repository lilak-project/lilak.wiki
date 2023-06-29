`LKLogger` class is logger manager for lilak. It contains 7 different categories and can print out to logger file with/without printing out to the screen. In general, `LKLogger` should be used inside all the project tasks and containers.

## General usage

The categories are:
- `cout`
- `test`
- `info`
- `list(0)` : list catches an list index and print out using the index 
- `warning`
- `error`
- `debug`

Follwing script print out 7 different logger message to the screen and to the file `testing_logger.log`.

```cc
#include "LKLogger.h"

void run_logger()
{
    lk_logger("testing_logger.log");

    e_cout    << "This is message using e_cout   " << endl;
    e_test    << "This is message using e_test   " << endl;
    e_info    << "This is message using e_info   " << endl;
    e_list(0) << "This is message using e_list(0)" << endl;
    e_warning << "This is message using e_warning" << endl;
    e_error   << "This is message using e_error  " << endl;
    e_debug   << "This is message using e_debug  " << endl;
}
```
output:
```bash
> root run_logger.C
root [0]
Processing run_logger.C...
Log file is set: testing_logger.log
This is message using e_cout
test> This is message using e_test
info> This is message using e_info
   0. This is message using e_list(0)
warn> This is message using e_warning
error> This is message using e_error
+42  /home/lilak/source/base/temp/run_logger.C # This is message using e_debug
root [1]
```

## Turning all message off

Using `lk_set_message(false)` will turn all the message off.

```cc
#include "LKLogger.h"

void run_logger()
{
    lk_logger("testing_logger.log");
    lk_set_message(false);

    e_cout    << "This is message using e_cout   " << endl;
    e_test    << "This is message using e_test   " << endl;
    e_info    << "This is message using e_info   " << endl;
    e_list(0) << "This is message using e_list(0)" << endl;
    e_warning << "This is message using e_warning" << endl;
    e_error   << "This is message using e_error  " << endl;
    e_debug   << "This is message using e_debug  " << endl;
}
```
output:
```bash
> root run_logger.C
root [0]
Processing run_logger.C...
Log file is set: testing_logger.log
root [1]
```

## Turning categories on/off

```cc
#include "LKLogger.h"

void run_logger()
{
    lk_logger("testing_logger.log");
    lk_set_cout(true);
    lk_set_test(false);
    lk_set_info(true);
    lk_set_list(false);
    lk_set_warning(false);
    lk_set_error(false);
    lk_set_debug(false);

    e_cout    << "This is message using e_cout   " << endl;
    e_test    << "This is message using e_test   " << endl;
    e_info    << "This is message using e_info   " << endl;
    e_list(0) << "This is message using e_list(0)" << endl;
    e_warning << "This is message using e_warning" << endl;
    e_error   << "This is message using e_error  " << endl;
    e_debug   << "This is message using e_debug  " << endl;
}
```
output:
```bash
> root run_logger.C
root [0]
Processing run_logger.C...
Log file is set: testing_logger.log
root [1]
```


