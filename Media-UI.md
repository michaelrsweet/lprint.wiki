LPrint provides a custom media chooser that allows users to configure custom label sizes for a printer.

Source files:

- "lprint-common.c": Functions
- "lprint.h": Definitions

API
===


lprint_cmedia_t
--------------

```c
typedef struct lprint_cmedia_s              // Custom label sizes (per-printer/source)
{
  char custom_name[PAPPL_MAX_SOURCE][128];  // Custom media size names
} lprint_cmedia_t;
```

The `lprint_cmedia_t` structure records custom label sizes for each media source. Each custom name is a PWG self-describing media size name.


lprintMediaLoad
---------------

```c
bool     lprintMediaLoad(pappl_printer_t *printer, pappl_pr_driver_data_t *data);
```


lprintMediaMatch
----------------

```c
const char *lprintMediaMatch(pappl_printer_t *printer, int source, int width, int length);
```


lprintMediaSave
---------------

```c
bool     lprintMediaSave(pappl_printer_t *printer, pappl_pr_driver_data_t *data);
```


lprintMediaUI
-------------

```c
bool     lprintMediaUI(pappl_client_t *client, pappl_printer_t *printer);
```


lprintMediaUpdate
-----------------

```c
void     lprintMediaUpdate(pappl_printer_t *printer, pappl_pr_driver_data_t *data);
```
