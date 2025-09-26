Blank cells indicate unknown data.

WSL does not support `winsize` pixels on any terminal.

| Terminal | Platform | Version | `TERM` | `COLORTERM` | `TERM_PROGRAM` | Other Environment Variables | Sixel | Sixel Alpha | [`winsize`](https://man7.org/linux/man-pages/man2/TIOCSWINSZ.2const.html) pixels | `\e[14t` | `\e[16t` | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Gnome Terminal | Linux | 3.46.8 | `xterm-256color` | `truecolor` | - | `GNOME_TERMINAL_SERVICE`, `GNOME_TERMINAL_SCREEN` | No |  | No | Yes | No |  |
| Konsole | Linux | 22.12.3 | `xterm-256color` | `truecolor` | - |  | Yes |  | Yes | Yes | Yes | Uses first Sixel color as backgorund. |
| xfce4-terminal | Linux | 1.0.4 | `xterm-256color` | `truecolor` | - |  | No |  | No | Yes | No |  |
| Windows Terminal | Windows | 1.21.12111.0 | - | - | - | `WT_SESSION` | Yes |  | Yes | Yes | No | Does weird Sixel stuff. |
| Windows Console | Windows |  | - | - | - |  | No |  | Yes | No | No |  |
| Terminal | macOS | 2.15 (464) | `xterm-256color` | `truecolor` | `Apple_Terminal` |  | No |  | Yes | Yes | No |  |
| xterm | Linux | 379 | `xterm` | - | - |  | Yes |  | Yes |  |  |  |
| VS Code | Windows | 1.103.0 | - | `truecolor` | `vscode` |  | Yes | Yes | Yes | Yes | Yes |  |
| Alacritty | Linux | 0.11.0 | `alacritty` | `truecolor` | - | `ALACRITTY_SOCKET`, `ALACRITTY_LOG`, `ALACRITTY_WINDOW` | No |  | Yes | Yes | No |  |
| Kitty | Linux | 0.26.5 | `xterm-kitty` | `truecolor` | - |  | No |  | Yes | Yes | Yes |  |
| iTerm2 | macOS | 3.5.14 | `xterm-256color` | `truecolor` | `iTerm.app` |  | Yes |  | Yes | Yes | No | Adds own solid-color background. |
| Rio | Linux |  | `rio` | `truecolor` | `rio` | `TERM_PROGRAM_VERSION` | Yes |  |  |  |  | Cuts off top of sixel image. Uses first Sixel color as backgorund. |
| Alacritty | Windows | 0.15.1 | `xterm-256color` | `truecolor` | - |  |  |  | Yes | Yes | No |  |
| WezTerm | Linux | 20240203-110809-5046fc22 | `xterm-256color` | `truecolor` | `WezTerm` | `TERM_PROGRAM_VERSION`, `WEZTERM_EXECUTABLE`, `WEZTERM_UNIX_SOCKET`,  `WEZTERM_PANE`, `WEZTERM_EXECUTABLE_DIR` | Yes | Yes | Yes | Yes | Yes |  |
| WezTerm | Windows | 20240203-110809-5046fc22 | `xterm-256color` | `truecolor` | `WezTerm` |  |  |  | Yes | Yes | Yes |  |
| Hyper | Windows | 3.4.1 | `xterm-256color` | `truecolor` | `Hyper` |  |  |  | Yes | No | No |  |
| foot | Linux | 1.13.1 | `foot` | `truecolor` | - |  | Yes | Yes | Yes | Yes | Yes |  |
| Guake | Linux | 3.9.0 | `xterm-256color` | `truecolor` | `guake` | `GUAKE_TAB_UUID` | No |  |  |  |  |  |
| PuTTY | Windows |  | - | - | - |  |  |  |  |  |  |  |
| mintty | Windows |  | `xterm` | - | `mintty` |  |  |  |  |  |  |  |
| Ghostty | Windows |  | `xterm-ghostty` | `truecolor` | `ghostty` | `WT_SESSION` |  |  |  |  |  |  |
| tmux | Linux |  | `tmux-256color` | `truecolor` | `tmux` | `TMUX`, `TMUX_PANE` | Yes | Yes |  |  |  |  |
| Contour | Linux |  | `contour` | `truecolor` | - | `TERMINAL_NAME`, `TERMINAL_VERSION_STRING`, `TERMINFO`, `TERMINAL_VERSION_TRIPLE` | Yes | Yes |  |  |  |  |
| Bobcat | Linux |  | `xterm-256color` | `truecolor` | - |  | Yes | Yes |  |  |  |  |
| Contour | Windows |  | - | `truecolor` | - |  |  |  |  |  |  |  |
| ANSICON | Windows |  | - | - | - | `ANSICON` |  |  |  |  |  |  |
| Darktile | Linux |  | `xterm-256color` | `truecolor` | - |  | Yes | Yes |  |  |  |  |
| mlterm | Linux |  | `xterm` | `truecolor` | - | `MLTERM` | Yes | Yes |  |  |  |  |
| Wave | Windows |  | `xterm-256color` | - | `waveterm` |  |  |  |  |  |  |  |
| Warp | Windows |  | - | - | - |  |  |  |  |  |  |  |