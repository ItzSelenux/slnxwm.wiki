# Where are the keybinds?
the keybinds are on `config.def.h` starting from the line `80`

# Keybinds 
### Keybind format 

 the keybind format is `modifier,       XK_KEY , Function, Argument`

### Keybind Examples:

Super+Space = Rofi

`    { MODKEY,                           XK_space,       spawn,          {.v = rofi } },`

Ctrl+Super+T = Console emulator

`    { MODKEY|ControlMask                           XK_T,       spawn,          {.v = console } },`

Shift+Q = Quit DWM

` { ControlMask|ShiftMask,           XK_Q,      quit,           {0} } `

i recomend to follow default keybinds to modify or add some

# Custom Commands

between line `72` and `77` there is the commands, you can modify or add a custom command

### Custom Command Format
`static const char *name[] = {"command", "parameter", NULL };`

### Custom Command Examples

Open File Manager:

`static const char *explorer[]  = {  "nemo", NULL };`

Open Screenshooter

`static const char *print [] =  { "mate-screenshot", "-i", NULL };`

Open Rofi

`static const char *rofi[] = {"rofi", "-show", "drun", NULL };`
