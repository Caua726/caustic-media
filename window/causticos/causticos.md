# CausticOS windows

A window on CausticOS is a client of its window manager: a channel carrying
32-byte messages and a segment the program draws into, protocol 4 as the
causticos repository's `userspace/lib/wmproto` defines it. `proto.cst` speaks
it; `backend.cst` is the window.

```
causticos/
  proto.cst     the messages, packing, a reader that assembles them
  backend.cst   the window: surface, frames, alpha and scale, input, popups, the selections, drag and drop
  look.cst      the system's colours as the desktop's settings
```

## The surface

The program draws into memory of its own, width × height with no gap between
rows — what a target is. The window manager reads a segment whose rows are as
long as the screen is wide, so that a resize changes how much of it is used,
not where rows start; `submit` copies the frame in. The segment holds two
buffers: one shown, one written. A frame goes up with `PRESENT`, and the next
is written once `FRAME` says the other buffer is free; a submit that comes
sooner waits for it and is the one shown. What is copied is this frame's
damage and the last one's, which the buffer written now has not seen.

## Alpha and the scale

The `HELLO` asks for the window manager's scale always, and for alpha when
the window was opened to be seen through (`Config.transparent`: the
toolkit's windows, for the shadow round their frame and their rounded
corners, and its popups). `OUTPUT` answers it, before opening returns: the
scale in 120ths, and whether the alpha is composed. With it granted a frame
goes into the segment premultiplied (`gpu/bgra.cst`), as the compositor
reads it, and `device.transparent` and `device.composited` say 1; without it
— not asked, or a window manager that never answers — the window is opaque
and one to one, as it always was.

Every number on the channel stays a physical pixel — the window's size, the
pointer, size hints, a popup's place — as the device's own numbers are: the
scale is only how many of them the toolkit lays a logical one out over
(`device.scale_120`, `display.scale`). The window manager's `scale` changed
while the window is open comes as another `OUTPUT`, told as `SETTINGS`, the
toolkit then laying out again at it, as it does on Wayland; the alpha coming
or going would come as `COMPOSITOR`.

## Windows, dialogs, popups

The first window is the key the program was started with (`KEY_WM`). Every
other one — a second window, a dialog, a popup — is asked for on its owner's
channel (`WINDOW_NEW`) and its own channel comes back there; opening one waits
for that answer, and for `WELCOME`. A popup is placed by the window manager
against a rectangle of its owner, with `positioner.cst`'s anchor, gravity and
adjustments, which are the protocol's own numbers; `POPUP_PLACED` says where.

## The frame

The toolkit draws its own title bar. `SET_FRAME a=0` asks the window manager
for none of its own; a press on the toolkit's title bar or edge becomes
`MOVE_RESIZE` (the drag is then the window manager's, and the press is said to
be up, `BUTTON_TAKEN`), its buttons `SET_STATE`, and `STATE` tells it when it
is maximised or minimised.

## Input

`KEY` carries what the layout made of the key — a code point, or a named key —
its modifiers and its set-1 scancode. The key a program sees is the named key
or the character's (a capital is its letter's key); a shortcut is matched
against the letter where a US keyboard has it, from the scancode; what it
typed comes as `TEXT` unless Ctrl, Alt or Super were held. The pointer comes as
a button mask and a position: `BUTTON_DOWN`/`UP` for each bit that changed,
`MOTION`, `ENTER` and `LEAVE` at the content's edge (`POINTER_TRACK` asks for
motion with no button held). An input method's composition is `IME_PREEDIT`,
its result `IME_COMMIT`.

## Drag and drop

Both ways, in four formats: files (absolute paths, one a line), text, a PNG's
bytes and HTML — which transfer.cst names `text/html`, so a drop of it is
`NAMED` and taken with `drop_answer_named`. A drag out begins from a press
still held (`DRAG_START`, after `DRAG_ICON` when there is an image, at most
256 pixels a side); the window manager takes the pointer and the press is said
to be up, taken. When it is let go over a window that takes it, the window
manager asks for the one format chosen (`DRAG_SEND`), and the bytes go in a
segment (`DRAG_DATA`) the window manager hands on as it is. `DRAG_END` is
`DRAG_DONE`, with the action done, 0 for none. The offer is copied at the
start and kept until then.

## The clipboard and the primary selection

Both, in the four formats drag and drop carries: files, text, a PNG and
HTML (`text/html`, a `NAMED` format, asked for with
`clipboard_request_named`). Copying sends the window manager only which
formats there are (`SEL_OFFER`) and keeps a copy of the offer; when another
program pastes, the window manager asks for the one format it wants
(`SEL_SEND`) and the bytes go in a segment (`SEL_PUT`) it hands on as it is
(`SEL_DATA`) — what is offered on demand, an image's PNG, is made only then.
Pasting asks for a format (`SEL_GET`; 0 for which there are). Files arrive
as `text/uri-list`, as elsewhere. Only the focused window is given the data,
as the window manager wants. `clipboard_watch.follow` asks for `SEL_CHANGED`,
a `CLIPBOARD_CHANGED` with the selection and its formats. The primary is
what the toolkit fills by selecting and pastes with the middle button. A
selection is the window's while it is open: when it closes, the selection is
empty, as on X11 with no clipboard manager.

## Opening a file

`window/open.cst` hands a file's path to the window manager
(`SPAWN_NAMED`), with the program the system's file manager opens it with: a
`.cse` is run, a folder opens in `files`, a picture in `imgview`, a WAV in
`aplay`, anything else in `vic`. A web link has nothing to open it.

## The desktop's settings

The system's colours are in `/etc/look`, which it ships, and `/var/look`,
the user's, over it key by key (`look dark`, `look light` write it).
`look.cst` reads of them what the toolkit's settings have a word for: the
mode, dark or light, and the accent of the palette in use; the rest of the
palettes are the system's own drawing. Once `read_settings` has read them,
both files are watched (`SYS_WATCH`): a change is `SETTINGS` in the next
window pumped that is not a popup, and `window/wait.cst` sleeps on the
watches beside the channel, so a program asleep wakes for it. ui/'s host
reads the settings again then, as on X11, and the theme turns.

## Icons

`ui/icon_theme.cst` finds, where no freedesktop theme has a name, the
system's own CSIF icons under `/icons`: a freedesktop name one of the
families pictures (`folder`, `inode-directory`, `image-x-generic`,
`text-x-generic`, `text-x-script`, `audio-x-generic`,
`application-x-executable`, `utilities-terminal`,
`application-octet-stream`, `unknown`, `user-trash`, `edit-copy`,
`edit-cut`, `edit-find`, `system-search`, `accessories-text-editor`,
`system-shutdown`, `network-wired`, `network-workgroup`, `input-keyboard`,
`utilities-system-monitor`, `media-record`) from `/icons/kind`, else a
family or an application by its own name. They are one size, 56 pixels.

## What it does not have

No named formats other than `text/html`, and no DIB beside a PNG. No
window geometry inside the surface, as Wayland's: the shadow the toolkit
draws round its frame is part of the window to the window manager — placed,
tiled and snapped with it; a maximised window has none.

## Fonts

The toolkit's text comes from `/fonts` (`window/fonts.cst`), which the
causticos `media` profile fills with Noto Sans and Noto Sans Mono — the
desktop and its fonts (`caustic-mk run iso -- --profile media`); the plain
desktop has none. No index is kept: the
root lives in memory and is made again at every boot.

## Testing

`tools/causticos/run.sh` builds tests for `caustic-x86_64`, puts them on a
root image beside the repository's `testdata/` and runs them in one headless
boot of QEMU. `clip_test`, `drag_test`, `open_test`, `look_test`,
`output_test` and `popup_test` play the window manager on a channel of their
own.
