Table of Contents
=================

  * [Porting Notes](#porting-notes)
    * [mpconfigport.h](#mpconfigporth)
      * [Define port specific access to Micropython VM state](#define-port-specific-access-to-micropython-vm-state)
      * [Root pointers](#root-pointers)
      * [MP_PLAT_PRINT_STRN](#mp_plat_print_strn)
      * [MICROPY_MAKE_POINTER_CALLABLE](#micropy_make_pointer_callable)
      * [MP_SSIZE_MAX](#mp_ssize_max)
      * [UINT_FMT/INT_FMT](#uint_fmtint_fmt)
      * [alloca()](#alloca)
  * [Internals - specific details useful for implementing new built-in modules and types](#internals---specific-details-useful-for-implementing-new-built-in-modules-and-types)
    * [mp_obj_t](#mp_obj_t)
    * [mp_obj_str_get_str](#mp_obj_str_get_str)
    * [Integer handling functions](#integer-handling-functions)
  * [Implementing a built-in module/type](#implementing-a-built-in-moduletype)
    * [Instance methods stmhal/uart.c](#instance-methods-stmhaluartc)
    * [Module registration stmhal/modpyb.c](#module-registration-stmhalmodpybc)
  * [Memory Management and Garbage Collection](#memory-management-and-garbage-collection)
    * [m_new0()](#m_new0)
    * [m_malloc0()](#m_malloc0)
    * [gc_alloc() Method](#gc_alloc-method)
  * [Strings, QStrings](#strings-qstrings)
    * [C-strings](#c-strings)
    * [Q-string Runtime creation](#q-string-runtime-creation)
    * [MP_OBJ_QSTR_VALUE](#mp_obj_qstr_value)
  * [Public Data Structures](#public-data-structures)
    * [mp_map - key-value map](#mp_map---key-value-map)

Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc)

# Porting Notes

This documentation is a collection of notes resulting from steps when porting Micropython to a generic RTOS environment.

## mpconfigport.h

### Define port specific access to Micropython VM state

- declaration of the macro in **mpconfigport.h**
- this usually doesn't require anything special:

```
#define MP_STATE_PORT MP_STATE_VM
```

### Root pointers
- the root pointers are provided by the
  ```MICROPY_PORT_ROOT_POINTERS``` macros in mpconfigport.h. Root
  pointers typically contain:
  - readline history buffer
  - global instances of e.g. UART ports
  - keyboard interrupt object
    

### MP_PLAT_PRINT_STRN

- default implementation seems sufficient as it redirects to ```mp_hal_stdout_tx_strn_cooked```

### MICROPY_MAKE_POINTER_CALLABLE

Cortex-M3/M4 architecture require bit 0 to be set. Otherwise, default
implementation is provided.


### MP_SSIZE_MAX

Default to SSIZE_MAX (provided by C lib?)

### UINT_FMT/INT_FMT

Porting is not needed ```mpconfig.h``` provides sufficient defaults

### alloca()

Micro Python implementation extensively uses alloca() function that
allocates space on the current stackframe of the caller (see man
page). The implementation is heavily platform dependent, however, we
can assume that most platforms should be able to deal with standard
implementation in newlib.

# Internals - specific details useful for implementing new built-in modules and types

## mp_obj_t

It is an opaque type, defined as not compatible with any other type, and requiring MP_OBJ_FROM_PTR(), MP_OBJ_TO_PTR() macros to be accessed. Historically, it was defined as void*, and some ports still use shortcuts to access it, but it's no longer correct as of now.

## mp_obj_str_get_str


## Integer handling functions

The following functions allow converting

- converts any object to integer, raises an exception if conversion is
  not possible:
```
mp_int_t mp_obj_get_int(mp_const_obj_t arg);
```

- converts any object to integer and truncates it if it exceeds the
  machine integer size
```
mp_int_t mp_obj_get_int_truncated(mp_const_obj_t arg);
```

- similar to ```mp_obj_get_int```, however, it doesn't raise an
  exception and indicates failure by a boolean
```
bool mp_obj_get_int_maybe(mp_const_obj_t arg, mp_int_t *value);
```

# Implementing a built-in module/type


## Instance methods ```stmhal/uart.c```

Actual wrapper code that calls the implementation

```
/// \method any()
/// Return `True` if any characters waiting, else `False`.
STATIC mp_obj_t pyb_uart_any(mp_obj_t self_in) {
    pyb_uart_obj_t *self = self_in;
    if (uart_rx_any(self)) {
        return mp_const_true;
    } else {
        return mp_const_false;
    }
}
```

Define each method using ```MP_DEFINE_CONST_FUN_OBJ_*``` macro
depending on the number of arguments.

```
STATIC MP_DEFINE_CONST_FUN_OBJ_1(pyb_uart_any_obj, pyb_uart_any);
```

Map all local elements (including class constants):

```
STATIC const mp_map_elem_t pyb_uart_locals_dict_table[] = {
    // instance methods
    { MP_OBJ_NEW_QSTR(MP_QSTR_any), (mp_obj_t)&pyb_uart_any_obj },

    // class constants
    { MP_OBJ_NEW_QSTR(MP_QSTR_RTS), MP_OBJ_NEW_SMALL_INT(UART_HWCONTROL_RTS) },
    { MP_OBJ_NEW_QSTR(MP_QSTR_CTS), MP_OBJ_NEW_SMALL_INT(UART_HWCONTROL_CTS) },
```

Define local dictionary:

```
STATIC MP_DEFINE_CONST_DICT(pyb_uart_locals_dict, pyb_uart_locals_dict_table);
```


Finally, define the new type:

```
const mp_obj_type_t pyb_uart_type = {
    { &mp_type_type },
    .name = MP_QSTR_UART,
    .print = pyb_uart_print,
    .make_new = pyb_uart_make_new,
    .getiter = mp_identity,
    .iternext = mp_stream_unbuffered_iter,
    .stream_p = &uart_stream_p,
    .locals_dict = (mp_obj_t)&pyb_uart_locals_dict,
};
```

## Module registration ```stmhal/modpyb.c```

The new type can now be registered within a module:

```
STATIC const mp_map_elem_t pyb_module_globals_table[] = {
    { MP_OBJ_NEW_QSTR(MP_QSTR___name__), MP_OBJ_NEW_QSTR(MP_QSTR_pyb) },

    { MP_OBJ_NEW_QSTR(MP_QSTR_UART), (mp_obj_t)&pyb_uart_type },
};


const mp_obj_module_t pyb_module = {
    .base = { &mp_type_module },
    .name = MP_QSTR_pyb,
    .globals = (mp_obj_dict_t*)&pyb_module_globals,
};
```

# Memory Management and Garbage Collection

MP allocates memory via the ```gc_alloc()``` call.
Most objects are being instantiated via ```m_new0()```

## ```m_new0()```

Is an alias that allows creating a specified number of objects. Effectively it delegates all work to ```m_malloc0()```. 

## ```m_malloc0()```

Uses ```malloc()``` to perform the actual allocation. However, this is not a true libc malloc. It is an alias to ```gc_alloc()```

## ```gc_alloc()``` Method
If it fails to find sufficient amount of free memory and GC autocollection is enabled
(default) it triggers ```gc_collect()```

# Strings, QStrings

## C-strings
- ```qstr_str()``` - provides C-string representation of a qstring

- ```mp_obj_get_type_str()``` provides C-string that represents the type name

## Q-string Runtime creation

Runtime creation of qstr objects from C-strings is provided by
```qstr_from_str{n}()``` functions. Such a string is further managed by the internal qstring pool.

An object representation of the qstring (```mp_obj_t```) is provided by ```MP_OBJ_NEW_QSTR()``` macro.

Example of creating a q-string and getting its object representation: 

```
MP_OBJ_NEW_QSTR(qstr_from_str(c_string))
```

## MP_OBJ_QSTR_VALUE
This macro converts an mp_obj_t to qstring - assuming that such an
object is a **qstring**. Therefore, the code using this macro, has to
be sure or explicitely check for the ```mp_obj_t`` type being qstring
(```MP_OBJ_IS_STR()```).

# Public Data Structures
## mp_map - key-value map 
```mp_map``` is a standard data structure that provides key-value
store using a simple hashing function. It has a very simple interface
that provides the ```mp_map_lookup()```. This method allows
adding/removing or just a simple lookup in the map based on the flags
specified by [mp_map_lookup_kind_t](https://github.com/micropython/micropython/blob/master/py/obj.h#L359).
