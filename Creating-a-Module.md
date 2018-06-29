I want to add C functions as a Python module. I am using an Itsy Bitsy m0 Express.
The makefile is located in [ports/atmel-samd](https://github.com/adafruit/circuitpython/tree/master/ports/atmel-samd).
# Build Circuit Python
The first thing I did was to follow [Dan Halbert's "Build CircuitPython" tutorial](https://learn.adafruit.com/building-circuitpython/build-circuitpython).  Things I did differently:
* Forked the version of circuitpython tagged 3.0.0-rc.0 .  I wanted to start with the latest release candidate of circuitpython 3.  After this, I cloned to a local copy and then ran ```git submodule update --init --recursive``` as Dan documented.
* Used the instructions located [here](https://learn.adafruit.com/adafruit-feather-m0-express-designed-for-circuit-python-circuitpython/uf2-bootloader-details) to replace the bootloader.

# Test 1 - Repro "Adding a Module"

The code I used/modified for these tests are located [here](https://github.com/BitKnitting/wakey_circuitpython).

For this test, I want to follow the steps to add a module that is outlined in [the Micropython documentation](http://micropython-dev-docs.readthedocs.io/en/latest/adding-module.html). I closely followed the steps.  I did not do the step about modifying the esp8266.ld file. 

I created the mymodule.c file within the atmel-samd/mymodule directory I created. The only difference was the include files.  The copy/pasted the include files from rtc's __init__.c:
```
#include "py/obj.h"
#include "py/runtime.h"
```
instead of the include files used in the doc.

I then modified the atmel-samd makefile to include mymodule.c as described in the doc.

Now...on to making the firmware.uf2 file...  
To make the uf2, the make command takes in the name of the board.  I found names that can be used at circuitpython/circuitpython/ports/atmel-samd/boards:
```
arduino_zero
circuitplayground_express
circuitplayground_express_crickit
feather_m0_adalogger
feather_m0_basic
feather_m0_express
feather_m0_express_crickit
feather_m0_rfm69
feather_m0_rfm9x
feather_m0_supersized
feather_m4_express
gemma_m0
itsybitsy_m0_express
itsybitsy_m4_express
metro_m0_express
metro_m4_express
pirkey_m0
trinket_m0
trinket_m0_haxpress
ugame10
```
## Test 1A: No Functions
YIPPEE! The first test that does not include any functions worked!
## Test 1B: With Function
Note: From what I can tell, modifying ```qstrdefsport.h``` is no longer needed.  I ignored this step...and...
```
>>> import mymodule
>>> dir(mymodule)
['__name__', 'hello']
>>> mymodule.hello()
Hello world!
```
YIPPEE!!!!!


What I will try is to extend [the rtc module that is in the circuitpython build](https://github.com/adafruit/circuitpython/tree/master/shared-bindings/rtc).
# File Locations
circuitpython/shared-bindings/microcontroller -> has the code for the microcontroller module (see p. 31 of https://media.readthedocs.org/pdf/circuitpython/latest/circuitpython.pdf)  
maybe put a deep_sleep routine here...

...there is also the time module...
from circuitpython\shared-bindings\time\__init__.c:

```
STATIC const mp_rom_map_elem_t time_module_globals_table[] = {
    { MP_ROM_QSTR(MP_QSTR___name__), MP_ROM_QSTR(MP_QSTR_time) },

    { MP_ROM_QSTR(MP_QSTR_monotonic), MP_ROM_PTR(&time_monotonic_obj) },
    { MP_ROM_QSTR(MP_QSTR_sleep), MP_ROM_PTR(&time_sleep_obj) },
    #if MICROPY_PY_COLLECTIONS
    { MP_ROM_QSTR(MP_QSTR_struct_time), MP_ROM_PTR(&struct_time_type_obj) },
    #if MICROPY_LONGINT_IMPL != MICROPY_LONGINT_IMPL_NONE
    { MP_ROM_QSTR(MP_QSTR_localtime), MP_ROM_PTR(&time_localtime_obj) },
    { MP_ROM_QSTR(MP_QSTR_mktime), MP_ROM_PTR(&time_mktime_obj) },
    #endif // MICROPY_LONGINT_IMPL
    #endif // MICROPY_PY_COLLECTIONS
    #if MICROPY_LONGINT_IMPL != MICROPY_LONGINT_IMPL_NONE
    { MP_ROM_QSTR(MP_QSTR_time), MP_ROM_PTR(&time_time_obj) },
    #endif
};
```
makefile circuitpython\ports\unix\modtime.c has the c functions (like time_sleep_obj).
```  
  
STATIC mp_obj_t mod_time_time(void) {
#if MICROPY_PY_BUILTINS_FLOAT
    struct timeval tv;
    gettimeofday(&tv, NULL);
    mp_float_t val = tv.tv_sec + (mp_float_t)tv.tv_usec / 1000000;
    return mp_obj_new_float(val);
#else
    return mp_obj_new_int((mp_int_t)time(NULL));
#endif
}
STATIC MP_DEFINE_CONST_FUN_OBJ_0(mod_time_time_obj, mod_time_time);
    
STATIC MP_DEFINE_CONST_FUN_OBJ_1(mod_time_sleep_obj, mod_time_sleep);
  
STATIC mp_obj_t mod_time_sleep(mp_obj_t arg) {
#if MICROPY_PY_BUILTINS_FLOAT
    struct timeval tv;
    mp_float_t val = mp_obj_get_float(arg);
    double ipart;
    tv.tv_usec = round(modf(val, &ipart) * 1000000);
    tv.tv_sec = ipart;
    int res;
    while (1) {
        MP_THREAD_GIL_EXIT();
        res = sleep_select(0, NULL, NULL, NULL, &tv);
        MP_THREAD_GIL_ENTER();
        #if MICROPY_SELECT_REMAINING_TIME
        // TODO: This assumes Linux behavior of modifying tv to the remaining
        // time.
        if (res != -1 || errno != EINTR) {
            break;
        }
        mp_handle_pending();
        //printf("select: EINTR: %ld:%ld\n", tv.tv_sec, tv.tv_usec);
        #else
        break;
        #endif
    }
    RAISE_ERRNO(res, errno);
#else
    // TODO: Handle EINTR
    MP_THREAD_GIL_EXIT();
    sleep(mp_obj_get_int(arg));
    MP_THREAD_GIL_ENTER();
#endif
    return mp_const_none;
}  
  
STATIC mp_obj_t mod_time_localtime(size_t n_args, const mp_obj_t *args) {
    time_t t;
    if (n_args == 0) {
        t = time(NULL);
    } else {
        #if MICROPY_PY_BUILTINS_FLOAT
        mp_float_t val = mp_obj_get_float(args[0]);
        t = (time_t)MICROPY_FLOAT_C_FUN(trunc)(val);
        #else
        t = mp_obj_get_int(args[0]);
        #endif
    }
    struct tm *tm = localtime(&t);

    mp_obj_t ret = mp_obj_new_tuple(9, NULL);

    mp_obj_tuple_t *tuple = MP_OBJ_TO_PTR(ret);
    tuple->items[0] = MP_OBJ_NEW_SMALL_INT(tm->tm_year + 1900);
    tuple->items[1] = MP_OBJ_NEW_SMALL_INT(tm->tm_mon + 1);
    tuple->items[2] = MP_OBJ_NEW_SMALL_INT(tm->tm_mday);
    tuple->items[3] = MP_OBJ_NEW_SMALL_INT(tm->tm_hour);
    tuple->items[4] = MP_OBJ_NEW_SMALL_INT(tm->tm_min);
    tuple->items[5] = MP_OBJ_NEW_SMALL_INT(tm->tm_sec);
    int wday = tm->tm_wday - 1;
    if (wday < 0) {
        wday = 6;
    }
    tuple->items[6] = MP_OBJ_NEW_SMALL_INT(wday);
    tuple->items[7] = MP_OBJ_NEW_SMALL_INT(tm->tm_yday + 1);
    tuple->items[8] = MP_OBJ_NEW_SMALL_INT(tm->tm_isdst);

    return ret;
}
```

make a module.  Make a class in the method that goes to deep sleep.  Use RTC_Zero code.  Then wake up with button on reset pin.  Button causes LED to start blinking.

