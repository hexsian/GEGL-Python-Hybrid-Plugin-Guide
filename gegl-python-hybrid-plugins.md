# Hybrid GEGL + Python plug-ins for GIMP 3.2: giving a filter its own dialog

GIMP 3.2 filters are non-destructive: a GEGL operation is attached to a layer as a *layer effect* and can be re-edited later from the layer's **fx** list. The catch is that GIMP builds the editing dialog for you, from the operation's properties. A complex tool (a mesh editor, a puppet-warp canvas, a curves editor...) needs its own window, and GIMP currently has **no API for a plug-in to provide a custom dialog for a GEGL filter**.

This guide describes the pattern used by [Mesh Warp](https://github.com/hexsian/gimp-mesh-warp) and [Puppet Warp (ARAP)](https://github.com/hexsian/puppet-warp-gimp). It combines:

1. a **GEGL operation** (C) that does the pixel work and stores the editor state as properties,
2. a **Python plug-in** that provides the real editor window and applies/updates the filter,
3. a small **watcher** (C hook + persistent Python procedure) that, when you click the filter in the fx list, replaces GIMP's generic dialog with your editor.

The first two parts are clean, supported GIMP APIs. The watcher is a **workaround** that relies on GIMP 3.2's GTK 3 internals. Read [Limitations](#limitations) before depending on it.

Everything below was developed and verified on GIMP 3.2.x on Linux (Wayland); the Puppet Warp watcher is also verified on Windows (MSYS2 UCRT64). The code in this guide is distilled from those projects.

---

## 1. Architecture

```
 Menu: Filters > Deform > My Filter...                 fx list: click "My Filter"
          |                                                    |
          v                                                    v
 Python plug-in (editor window)                    GIMP opens its generic GEGL dialog
   - reads/writes the op's properties                          |
   - DrawableFilter.new(...) + append_filter                   | GtkWidget::map emission hook
          ^                                                    v
          |                                         C code inside the GEGL module
          |   open editor for (image, layer)          - hides the dialog (opacity 0)
          |                                           - writes   <tmp>/myop-trigger
 Persistent Python watcher  <----- file monitor ------ - waits   for <tmp>/myop-ack
   (plug-in-myop-watcher)                               - cancels the hidden dialog
          |                                                    ^
          +---- writes <tmp>/myop-claim, <tmp>/myop-ack -------+
```

Key idea: **the GEGL module is a shared library that GIMP loads into its own main process**, so C code in it can hook GTK there. The Python plug-in runs in a separate process (the usual GIMP plug-in model), so the two talk through files in the temp directory.

---

## 2. Part A: the GEGL operation as a state container

Design the operation so that **all editor state lives in its properties**. Re-editing is then just "read the properties of the existing filter".

```c
property_int    (cols, "Columns", 4)
property_string (grid_json, "Grid JSON", "")     /* editor state as JSON */
property_int    (pad_left, "Pad Left", 0)
property_int    (orig_width, "Original Width", 0)
```

Guidelines:

* Put anything complex into a **JSON string property**. Strings avoid locale problems with floats and let the editor evolve its state without new GEGL properties.
* Store whatever the editor needs to rebuild itself exactly (original size, padding, mode...), not just what the render needs.
* If the op grows the layer (auto-expand), keep the original rect in properties so re-editing can recover it.
* The operation does the **render**; it must be correct and fast on its own. The editor's preview may use extra exported functions (see below), but the committed result is always the GEGL op.

### Sharing the same `.so` with Python through `ctypes`

The same library can export plain C functions (preview renderer, solver, mesh math) that the Python editor loads with `ctypes.CDLL`. That avoids shipping a second binary and avoids NumPy. Practical rules:

* Export symbols explicitly (`__declspec(dllexport)` on Windows, default visibility on Linux). Windows without exports gives `function '...' not found`.
* Put an **ABI number** in the library and check it from Python, so a mismatched `.py` / `.so` pair fails with a clear message instead of crashing.
* Keep the GEGL op efficient on large images: implement `get_required_for_input` so each render chunk asks for **only the source pixels it needs**. Asking for whole cells made GIMP's own filter preview hog the CPU on a 9746x3416 image and made the editor's first pixel read take 9 to 17 seconds.

### Build notes

* Linux: `gcc -shared -fPIC ... $(pkg-config --cflags --libs gegl-0.4 glib-2.0 gtk+-3.0) -DMYOP_HAVE_GTK -Wl,-z,nodelete`
* Windows (MSYS2 UCRT64): same without `-fPIC` and `-Wl,-z,nodelete`; add `-static-libgcc`; avoid `-fopenmp` unless you ship `libgomp-1.dll` and `libwinpthread-1.dll`; install `mingw-w64-ucrt-x86_64-gtk3`.
* Guard all watcher code with `#ifdef MYOP_HAVE_GTK`, so the library still builds (and the plug-in still works through the menu) without GTK headers.

---

## 3. Part B: the Python plug-in

A normal GIMP 3 Python plug-in with an `ImageProcedure` registered under the Filters menu. Applying the result:

```python
filt = Gimp.DrawableFilter.new(drawable, "custom:myop", "My Filter")
cfg = filt.get_config()
for key, value in params.items():
    cfg.set_property(key, value)
drawable.append_filter(filt)
```

Re-editing: look for an existing filter of your operation on the drawable and read its config.

```python
def find_filter(drawable):
    for f in drawable.get_filters() or []:
        if f.get_operation_name() == "custom:myop":
            return f
    return None

cfg = find_filter(drawable).get_config()
grid = json.loads(cfg.get_property("grid-json"))
```

To commit a re-edit, set the properties on the existing filter's config instead of appending a second one.

This already gives you a working tool: Filters menu to create, Filters menu again to re-edit. The watcher below only makes the **fx list click** open the same editor.

---

## 4. Part C: the C hook inside the GEGL module

What happens when a user clicks a filter in the fx list: GIMP's filter tool opens a top-level `GtkDialog` titled with your operation's title, transient for the image window. Our hook recognises it, hides it, and signals Python.

### 4.1 Where to start: a constructor, then a retry timer

GEGL modules built with `gegl-op.h` generate `gegl_module_register()` themselves, so your own code starts from a constructor that runs when GEGL `dlopen()`s the module:

```c
__attribute__((constructor)) static void start (void) { ... }
```

Two things bite here:

1. **The constructor runs very early, before GTK is initialised**, so `g_signal_lookup ("map", GTK_TYPE_WIDGET)` returns 0 there. Do only cheap checks in the constructor, then `g_timeout_add (200, install, NULL)` and retry (we allow 100 tries, about 20 s) until the signal can be looked up.
2. **libgimp loads GEGL modules in every plug-in process** (file-jpeg, your own Python plug-in, ...), not just GIMP's main process. Only start the hook when `g_get_prgname ()` begins with `"gimp"`. In the other processes log and return.

Also set an environment guard (`g_setenv ("MYOP_WATCH_ACTIVE", "1", TRUE)`) so only one copy of the module owns the hook, and link with `-Wl,-z,nodelete` on Linux. On Windows pin the DLL instead:

```c
HMODULE self = NULL;
GetModuleHandleExA (GET_MODULE_HANDLE_EX_FLAG_PIN |
                    GET_MODULE_HANDLE_EX_FLAG_FROM_ADDRESS,
                    (LPCSTR) &start, &self);
```

Without this, GEGL may unload the module while the hook still points into it.

### 4.2 The emission hook

```c
hook = g_signal_add_emission_hook (g_signal_lookup ("map", GTK_TYPE_WIDGET),
                                   0, map_hook, NULL, NULL);
```

The hook only runs when some widget is mapped, so it costs nothing while idle (no polling, no timer). In the hook, check cheaply and reject quickly:

* `GTK_IS_DIALOG (w) && gtk_widget_is_toplevel (w)`
* the window title contains your operation's title (some themes put the title in a `GtkHeaderBar`, so check both),
* not already `pending`, and not within 500 ms of the last trigger (rate limit).

On a hit:

```c
gtk_widget_set_opacity (w, 0.0);              /* invisible at once: no flash */
g_idle_add_full (G_PRIORITY_HIGH, close_idle, g_object_ref (w), NULL);
```

The hook must always return `TRUE` so it stays installed.

### 4.3 Trigger, claim, ack

In `close_idle` (high-priority idle, so GIMP's own idle work does not run first):

1. delete any stale `ack` and `claim` files,
2. write the **trigger file** with `g_file_set_contents` (atomic: write temp file, rename),
3. start a 5 ms timeout that polls for the **ack** file.

The trigger file content is `"1\n<title of the image window the dialog belongs to>"` (see [Part E](#6-part-e-opening-the-right-image-and-layer)).

The wait has two deadlines:

* **4 s** if nobody answers (no watcher running): then the hidden dialog is cancelled anyway so it can never be left behind.
* **120 s** once Python writes the **claim** file ("I took the trigger and I am building the editor"). Building the editor for a huge layer can take seconds; a fixed short timeout would close the GIMP dialog early and the editor would then appear to "time out".

When the ack arrives (or a deadline passes) call `gtk_dialog_response (dialog, GTK_RESPONSE_CANCEL)` and drop your reference.

**Why not cancel immediately?** Cancelling the generic dialog makes GIMP re-render the layer without the filter's preview, which is expensive on big images and competes with your editor's first pixel read. Ack only after the editor has drawn its first frame.

Windows detail: `g_unlink` on the ack file fails while the writer still has it open. Keep polling until the unlink succeeds or the deadline hits.

---

## 5. Part D: the persistent Python watcher

A second procedure in the same Python plug-in, of type `PERSISTENT`, started together with GIMP:

```python
def do_query_procedures(self):
    return [EDIT_PROC, WATCH_PROC]

def do_init_procedures(self):        # run at GIMP startup
    return [WATCH_PROC]

def do_create_procedure(self, name):
    if name == WATCH_PROC:
        proc = Gimp.Procedure.new(self, name, Gimp.PDBProcType.PERSISTENT,
                                  self.watch_run, None)
        proc.set_documentation("Watcher", "Re-opens the editor from the fx list.", name)
        proc.set_attribution("You", "You", "2026")
        return proc
    ...
```

The procedure body:

```python
def watch_run(self, procedure, config, data):
    procedure.persistent_ready()
    self.persistent_enable()
    state = {"busy": False}

    def fire():
        hint = read_hint()                 # 2nd line of the trigger file
        os.unlink(TRIGGER)                 # consume it
        write(CLAIM)                       # extend the C side's deadline
        target = find_target(hint)         # -> (image, drawable)
        if target is None:
            return write(ACK)
        state["busy"] = True
        try:
            self._watch_mode = True
            self.run(procedure, Gimp.RunMode.INTERACTIVE, target[0], [target[1]], None, None)
        finally:
            state["busy"] = False
            write(ACK)                     # no-op if already sent

    def on_event(mon, gfile, other, event):
        names = {f.get_basename() for f in (gfile, other) if f}
        if "myop-trigger" in names and event in (CREATED, CHANGES_DONE_HINT,
                CHANGED, RENAMED, MOVED_IN):
            GLib.idle_add(lambda: (fire(), False)[1], priority=GLib.PRIORITY_HIGH)

    mon = Gio.File.new_for_path(tmpdir).monitor_directory(
        Gio.FileMonitorFlags.WATCH_MOVES, None)
    mon.connect("changed", on_event)
    self._mon = mon                        # keep it alive
    GLib.MainLoop().run()
```

Details that matter:

* **File monitor, not polling.** `g_file_set_contents` writes a temp file and renames it, so the trigger arrives as `CREATED`, `MOVED_IN` or `RENAMED` (with the new name in the second argument). Use `WATCH_MOVES` and accept all of them. The persistent process then does no work while idle.
* **Send the ack on the editor's first draw**, from the editor's own `draw` handler (`GLib.idle_add` is fine), not when the window is created. Also send it in a `finally` so the hidden dialog is always released.
* **Busy editor:** if the user clicks the fx entry while an editor session is already running, consume the trigger and ack immediately. The hidden dialog just closes.
* **Run the editor in the watcher process.** It is the same plug-in, so call your normal `run()` with a flag (`_watch_mode`). `Gimp.ObjectArray` is not exposed to Python, so calling the PDB procedure with a drawables array from inside the plug-in is not an option.
* **Do not call `GimpUi.window_set_transient`** in watcher mode. The process started with GIMP, so the parent-window handle is stale, and on Wayland setting it is a fatal protocol error (Error 22) that kills the plug-in. Downside: the editor may not stay above the main window on every window manager.
* **Pre-warm** `GimpUi.init(...)` (and load your `ctypes` library) a few seconds after startup so the first fx click does not pay the GTK start-up cost. Make it optional via an env variable.
* **Give memory back** after each session in a persistent process: `gc.collect()`, and on Linux `ctypes.CDLL("libc.so.6").malloc_trim(0)`.
* **Windows:** if deleting the trigger fails because the C side still has it open, retry with a 25 ms timeout (up to about 40 times) instead of dropping the event.
* **Name everything per plug-in** (`myop-trigger`, `myop-ack`, `myop-claim`, procedure name, env variables). Two plug-ins using this pattern in the same GIMP (Mesh Warp and Puppet Warp do) coexist without clashing.

---

## 6. Part E: opening the right image and layer

With several images (tabs) and several layers carrying your filter, "the first layer that has the filter" is wrong. The hook knows more than it seems.

**Image.** The generic dialog is transient for the image window, whose title looks like:

```
*[photo] (imported)-1.0 (RGB color 8-bit ..., 2 layers) 736x787 – GIMP
        ^name        ^id.n
```

The C side writes that title into the trigger file (`gtk_window_get_transient_for (dialog)` then `gtk_window_get_title`). In Python, match `"%s-%d." % (image.get_name(), image.get_id())` against it, and scan the matching image first.

**Layer.** The user may click the fx entry of a layer that is not selected, and GIMP does not select it. But GIMP's own filter tool adds a **fresh preview filter** of your operation to the layer being edited, and it has the **highest filter id** (`filter.get_property("id")`). So:

```python
best = None   # (max filter id, layer, count of filters of this op on it)
for layer in walk_layers(image.get_layers()):
    ids = [int(f.get_property("id")) for f in layer.get_filters()
           if f.get_operation_name() == "custom:myop"]
    if ids and (best is None or max(ids) > best[0]):
        best = (max(ids), layer, len(ids))
if best and best[2] >= 2:      # original + preview => this is the edited layer
    return image, best[1]
```

Fallbacks, in order: the selected layer that carries the filter, any layer with the filter in the matched image, any image. (Layers with exactly one filter and no preview filter are not trusted as "being edited".)

Properties other than `id` give no hint: only `{'id': N}` is exposed on the Python side, so the "newest id" rule is what distinguishes the layer in practice.

---

## 7. Pitfalls we hit

| Symptom | Cause | Fix |
|---|---|---|
| Hook never installs (`started` never logged) | Constructor ran before GTK; `g_signal_lookup("map", ...)` returned 0 | Defer with a retry timer (Part C.1) |
| Log lines for `file-jpeg`, `file-png`, your own plug-in | libgimp loads GEGL modules in every plug-in process | Check `g_get_prgname()` starts with `gimp` |
| Crash after some time / dialogs reappear | GEGL unloaded the module while the hook was live | `-Wl,-z,nodelete` (Linux), pin the DLL (Windows) |
| Editor "times out" on big images | Short unclaimed deadline; GIMP rendering its preview in parallel; coarse source requests | Claim file extends deadline; tight `get_required_for_input` |
| Trigger lost | `g_file_set_contents` is a rename; only `CREATED` handled | Handle `MOVED_IN`, `RENAMED`, `CHANGES_DONE_HINT` too |
| Plug-in dies on Wayland with Error 22 | `window_set_transient` with a stale parent in the persistent process | Skip it in watcher mode |
| Second click does nothing while editor is open | Watcher busy | Consume the trigger and ack immediately |
| Always opens the same image/layer | Picked "first image/layer with the filter" | Window-title match + newest-filter-id rule (Part E) |
| `.dll` fails to load on a clean Windows | Built with `-fopenmp` or without `-static-libgcc` | Drop OpenMP or bundle the DLLs; `-static-libgcc` |
| `function ... not found` via ctypes on Windows | Symbols not exported | `__declspec(dllexport)` |
| Plug-in/lib version mismatch crashes | Old `.so` with new `.py` | ABI number checked at load |

---

## 8. Debugging

Give every layer of the pattern a debug switch and print **timestamps that match across C and Python** (for example wall-clock milliseconds modulo 1e6). The sequence you want to see, from GIMP started in a terminal:

```
[myop-watch] started, event-driven (after N retries)
[t=...] [myop-watch] dialog seen: title="My Filter"
[t=...] [myop-watch] dialog mapped
[t=...] [myop-py] watcher: trigger event
[t=...] [myop-py] watcher: claimed
[t=...] [myop-watch] editor claimed trigger
[t=...] [myop-py] watcher: chosen image id=... layer id=...
[t=...] [myop-py] dialog: first draw
[t=...] [myop-py] watcher: ack
[t=...] [myop-watch] closed dialog (acked)
```

Log the title of every top-level dialog the hook sees (`dialog seen: title=...`): the first thing to check on a new GIMP version is that the title still matches. Provide a kill switch (`MYOP_WATCH=0`) and a dry-run mode (`MYOP_WATCH=2`: log only, never touch the dialog), and always keep the menu entry working without the watcher.

---

## 9. Minimal skeletons

These are condensed from the working code and kept short on purpose. They were not compiled as standalone files; treat them as a starting point and compare with the real sources.

### C (inside your GEGL module)

```c
#ifdef MYOP_HAVE_GTK
#include <gtk/gtk.h>
#include <glib/gstdio.h>
#include <stdlib.h>
#include <string.h>

#define DLG_TITLE "My Filter"
#define ACK_TIMEOUT_US   (4   * G_USEC_PER_SEC)
#define CLAIM_TIMEOUT_US (120 * G_USEC_PER_SEC)

static gulong   hook_id;
static gboolean pending;
static gint64   last;

typedef struct { GtkWidget *w; gint64 deadline; gboolean claimed; } Wait;

static gchar *tmp (const char *n) { return g_build_filename (g_get_tmp_dir (), n, NULL); }

static gboolean
poll_ack (gpointer data)
{
  Wait *wt = data;
  gchar *ack = tmp ("myop-ack"), *claim = tmp ("myop-claim");
  gboolean acked = g_file_test (ack, G_FILE_TEST_EXISTS);

  if (!wt->claimed && g_file_test (claim, G_FILE_TEST_EXISTS))
    {
      wt->claimed  = TRUE;
      wt->deadline = g_get_monotonic_time () + CLAIM_TIMEOUT_US;
      g_unlink (claim);
    }
  g_free (claim);

  if (acked && g_unlink (ack) != 0 && g_get_monotonic_time () < wt->deadline)
    { g_free (ack); return G_SOURCE_CONTINUE; }          /* Windows: retry */
  g_free (ack);

  if (acked || g_get_monotonic_time () >= wt->deadline)
    {
      if (GTK_IS_DIALOG (wt->w))
        gtk_dialog_response (GTK_DIALOG (wt->w), GTK_RESPONSE_CANCEL);
      g_object_unref (wt->w);
      g_free (wt);
      pending = FALSE;
      return G_SOURCE_REMOVE;
    }
  return G_SOURCE_CONTINUE;
}

static gboolean
close_idle (gpointer data)
{
  GtkWidget *w = GTK_WIDGET (data);
  gchar *trig = tmp ("myop-trigger"), *ack = tmp ("myop-ack"), *claim = tmp ("myop-claim");
  GtkWindow *par = gtk_window_get_transient_for (GTK_WINDOW (w));
  const gchar *pt = par ? gtk_window_get_title (par) : NULL;
  gchar *buf = g_strdup_printf ("1\n%s", pt ? pt : "");
  Wait *wt = g_new0 (Wait, 1);

  g_unlink (ack);                       /* drop stale ack / claim */
  g_unlink (claim);
  g_file_set_contents (trig, buf, -1, NULL);
  g_free (buf); g_free (trig); g_free (ack); g_free (claim);

  wt->w = w;                            /* keeps our reference */
  wt->deadline = g_get_monotonic_time () + ACK_TIMEOUT_US;
  g_timeout_add (5, poll_ack, wt);
  return G_SOURCE_REMOVE;
}

static gboolean
map_hook (GSignalInvocationHint *ih, guint n, const GValue *params, gpointer d)
{
  GtkWidget *w;
  const gchar *t;
  gint64 now;

  if (n < 1 || !G_VALUE_HOLDS_OBJECT (&params[0])) return TRUE;
  w = g_value_get_object (&params[0]);
  if (!w || !GTK_IS_DIALOG (w) || !gtk_widget_is_toplevel (w)) return TRUE;

  t = gtk_window_get_title (GTK_WINDOW (w));      /* also try the header bar */
  if (!t || !strstr (t, DLG_TITLE) || pending) return TRUE;

  now = g_get_monotonic_time ();
  if (now - last < G_USEC_PER_SEC / 2) return TRUE;
  last = now;

  pending = TRUE;
  gtk_widget_set_opacity (w, 0.0);
  g_idle_add_full (G_PRIORITY_HIGH, close_idle, g_object_ref (w), NULL);
  return TRUE;                                     /* keep the hook */
}

static gboolean
install (gpointer data)
{
  static gint tries;
  guint sig = g_signal_lookup ("map", GTK_TYPE_WIDGET);

  if (hook_id) return G_SOURCE_REMOVE;
  if (!sig) return (++tries < 100) ? G_SOURCE_CONTINUE : G_SOURCE_REMOVE;
  hook_id = g_signal_add_emission_hook (sig, 0, map_hook, NULL, NULL);
  return G_SOURCE_REMOVE;
}

__attribute__((constructor)) static void
start (void)
{
  const char *prg = g_get_prgname ();

  if (getenv ("MYOP_WATCH") && !g_strcmp0 (getenv ("MYOP_WATCH"), "0")) return;
  if (getenv ("MYOP_WATCH_ACTIVE")) return;                 /* one owner */
  if (!prg || g_ascii_strncasecmp (prg, "gimp", 4) != 0) return;  /* main process only */
  /* Windows: pin the DLL here (GetModuleHandleExA, see Part C.1) */
  g_setenv ("MYOP_WATCH_ACTIVE", "1", TRUE);
  g_timeout_add (200, install, NULL);                       /* GTK is not up yet */
}
#endif /* MYOP_HAVE_GTK */
```

### Python (in your plug-in file)

```python
import os, json
from gi.repository import GLib, Gio

TMP     = GLib.get_tmp_dir()
TRIGGER = os.path.join(TMP, "myop-trigger")
CLAIM   = os.path.join(TMP, "myop-claim")
ACK     = os.path.join(TMP, "myop-ack")
OP      = "custom:myop"

def touch(path):
    try:
        with open(path, "w") as fh:
            fh.write("1")
    except Exception:
        pass

def read_hint():
    try:
        with open(TRIGGER, encoding="utf-8", errors="replace") as fh:
            parts = fh.read().split("\n", 1)
        return parts[1].strip() if len(parts) > 1 else ""
    except Exception:
        return ""

def walk(layers):
    for l in layers:
        yield l
        if l.is_group():
            yield from walk(l.get_children())

def op_filters(layer):
    return [f for f in layer.get_filters() or [] if f.get_operation_name() == OP]

def editing_layer(image):
    best = None
    for l in walk(image.get_layers() or []):
        ids = [int(f.get_property("id")) for f in op_filters(l)]
        if ids and (best is None or max(ids) > best[0]):
            best = (max(ids), l, len(ids))
    return best[1] if best and best[2] >= 2 else None

def find_target(hint):
    images = list(Gimp.get_images() or [])
    matched = [i for i in images if f"{i.get_name()}-{i.get_id()}." in hint]
    for img in matched + [i for i in images if i not in matched]:
        if matched and img is matched[0]:
            l = editing_layer(img)
            if l is not None:
                return img, l
        for d in img.get_selected_drawables() or []:
            if op_filters(d):
                return img, d
        for l in walk(img.get_layers() or []):
            if op_filters(l):
                return img, l
    return None
```

and in the plug-in class: `do_query_procedures`, `do_init_procedures`, `do_create_procedure` and `watch_run` as in [Part D](#5-part-d-the-persistent-python-watcher), with the editor's draw handler calling `touch(ACK)` on its first frame.

---

## 10. Limitations

* **It depends on GIMP internals.** The hook assumes the generic dialog is a top-level `GtkDialog` whose title contains your operation's title, transient for the image window, and that GIMP adds a preview filter with a newer id to the layer being edited. A GIMP update (for example a move to GTK 4) can break any of it. The menu entry keeps working regardless, so ship a kill switch.
* **It runs inside GIMP's main process** (the C hook) and keeps a resident Python process (the watcher). Both are idle when nothing happens, but you should say so in your README.
* **The editor window has no transient parent** in watcher mode, so it may not stay on top of the main window on every window manager.
* **Opening from fx is slower than from the menu on very large layers**, because GIMP renders its own filter preview while the editor starts (about 2 s versus 0.5 s on a ~10000x3500 px layer in our tests).
* **Sandboxes (Flatpak, Snap) are untested.** The temp directory and the module location differ there.
* The image-window title format and the filter-id behaviour were verified on GIMP 3.2.x only.

### What would remove the need for all of this

A supported way for a plug-in to register an editor for a GEGL operation, so that choosing the filter in the fx list calls a plug-in procedure instead of opening the generic dialog. If you build on this pattern and have a concrete use case, a request on GIMP's issue tracker (or a post on discourse.gimp.org first) with that use case is the most useful thing you can do for the next plug-in author.

---

## 11. Checklist for your own plug-in

1. GEGL op with all editor state in properties (JSON strings for the complex parts); tight `get_required_for_input`.
2. Python plug-in: menu procedure that applies the filter with `DrawableFilter.new` + `append_filter`, and re-edits by reading the existing filter's config.
3. Optional: `ctypes` exports from the same library, with an ABI check.
4. Watcher C: constructor + retry timer, `prgname` check, env guard, `nodelete`/DLL pin, map hook, trigger/claim/ack files, two deadlines.
5. Watcher Python: persistent procedure, file monitor with all rename events, claim, busy handling, ack on first draw and in `finally`, no `window_set_transient`, memory cleanup.
6. Right image and layer: window-title match and newest-filter-id rule, with fallbacks.
7. Debug logging with matching timestamps, a kill switch, a dry-run mode, and a README section that states the assumptions.
8. Test on a large image, with two images open, with two filtered layers, with the editor already open, and on Windows if you claim it.
