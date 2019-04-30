# Controlling/Configuring the hoverboard firmware through READVAL/WRITEVAL

protocol.c contains code to read and write data from the howverboard firmware in a generic way.

The table 'params' defines what happens when a specific code is sent as the code entry for READVAL or WRITEVAL.

Each entry in the table is in the form of a PARAMSTAT entry:

```C
typedef struct tag_PARAMSTAT {
    unsigned char code;     // code in protocol to refer to this
    char *description;          // if non-null, description
    char *uistr;          // if non-null, used in ascii protocol to adjust with f<str>num<cr>
    char ui_type;           // only UI_NONE or UI_SHORT
    void *ptr;              // pointer to value
    char len;               // length of value
    char rw;                // PARAM_R or PARAM_RW

    void (*preread)(void);                // function to call after write
    void (*postread)(void);                // function to call after write
    void (*prewrite)(void);                // function to call after write
    void (*postwrite)(void);                // function to call after write
} PARAMSTAT;
```

## code

this is the code to send to REAVAL or WRITEVAL to access this entry

## description

if non null, used to display a description in the ascii protocol help listings.

## uistr

if non-null, used in ascii protocol to adjust with f<str>num<cr>

## ui_type

UI_NONE or UI_SHORT - determines interpretation of 'num' in f<str>num<cr>

## ptr

this can be a pointer to the data to be read/written

## len

this is the length of data which can be read/written.

Note that it is valid to read/write LESS than this value. 

## rw

This defines if data is PARAM_R (1), or PARAM_RW (3)

## void preread(void)

this is an optional function to be called before the data is read - e.g. maybe the data must be copied with amutex to a safe reading memory location. 

## void postread(void)

this is an optional function to be called after the data is read - e.g. maybe you are reading a counter, and want it reset to zero after reading.

## void prewrite(void)

this is an optional function to be called before the data is written - e.g. maybe the data must be copied with a mutex to a safe reading memory location. 

## void postwrite(void)

this is an optional function to be called after the data is written - e.g. maybe writing to this 'code' actually does a lot more than write an area of memory - e.g. write to PID values may require a reset of PID routines.



# Adding functionality

Depending upon your requirements, the above structure should allow:

1/ easy adding of direct access to variables in memory, for readonly of read/write.  This is the simplest form of enhancement.

2/ ability to perform more complex functions upon reading or writing a 'code'
