Converted [minefetch.1](../blob/main/minefetch.1) to Markdown using Pandoc.

---

# NAME

`minefetch` — get Minecraft server information

# SYNOPSIS

`minefetch` \[`-CIPSbchqrx`\] \[`--bedrock-port` `port`\] \[`--color`
`color`\] \[`-i` `format`\] \[`-l` `lines`\] \[`-o` `output`\] \[`-p`
`version`\] \[`--query-port` `port`\] \[`--rcon-port` `port`\] \[`-s`
`size`\] \[`-t` `duration`\] \[`--version`\] \[`host`\[:`port`\]\]

# DESCRIPTION

The `minefetch` utility is a <span class="Xr">neofetch(1)</span> -like
tool for getting Minecraft server information.

The `host` argument may be a domain name or IP address. If `host` is an
IPv6 address, it must be wrapped in square brackets to also provide a
`port`. If no `host` is provided, **localhost** is used. The default
`port` is **25565** for Java Edition and **19132** for Bedrock.

The options are as follows:

`-b`, `--bedrock`  
Get Bedrock Edition server information. This flag will disable Java
Edition status.

`--bedrock-port` `port`  
The port to use for Bedrock Edition crossplay. This option is ignored
with `-b` as the positional `port` argument is used instead.

`-C`, `--no-crossplay`  
Disable checking for a Bedrock Edition server running on the same host.

`--color` `color`  
Override terminal color support detection. The supported `color`
arguments are:

**never**  
No color.

**always**  
At least basic ANSI colors.

**16**  
Basic ANSI colors.

**256**  
Indexed colors.

**true**  
True 24-bit color.

See <span class="Sx">ENVIRONMENT</span> for information on color support
detection.

`-c`, `--cracked`  
Check if the Java Edition server is running in offline mode. An
unauthenticated login request is sent, and the response is used to
determine the mode. Whitelist detection is done by reading the
disconnect message, although it is not accurate as servers can customize
the message.

Note that login attempts are logged in the server console and operators
will see an unexpected disconnect message there.

`-h`, `--help`  
Print usage information.

`-I`, `--no-icon`  
Disable printing the server icon.

`-i`, `--icon` `format`  
Server icon print format. The supported `format` arguments are:

**half**  
Default. Uses terminal colors and Unicode characters.

**sixel**  
*Experimental*. Uses the Sixel image format.

`-l`, `--max-list` `lines`  
Maximum number of lines to print for lists. The default value is **10**.

`-o`, `--output` `output`  
Output format. The supported `output` arguments are **print** and
**raw**. The default value is **print**. See <span class="Sx">Print
Output</span> and <span class="Sx">Raw Output</span>.

`-P`, `--no-palette`  
Disable printing the Minecraft color palette.

`-p`, `--proto` `version`  
Protocol version to use for Java Edition status and `--cracked`. The
`version` may be a Protocol Version Number or a version name. Version
names are taken from the Minecraft Wiki with some modifications for
brevity:

|                   |            |
|-------------------|------------|
| **Original**      | **Suffix** |
| Release Candidate | rc         |
| Pre-Release       | pre        |
| Snapshot          | snap       |

For example, “26.1.2 Release Candidate 1” becomes **26.1.2-rc1**.
Additionally, **latest** serves as an alias for the latest version known
at build time (see <span class="Sx">BUGS</span>.) The default value is
**latest**.

`-q`, `--query`  
Get Java Edition server information using the Query protocol. Some of
this information is already available via the status request and will
not be displayed unless the `-S` flag is passed to disable Java Edition
status. Most servers do not have this protocol enabled.

`--query-port` `port`  
The port to use for the Query protocol. Defaults to the `port` argument.

`-r`, `--rcon`  
Check whether the RCON protocol is enabled. Most servers do not have
this protocol enabled.

`--rcon-port` `port`  
The port to use for the RCON protocol. The default is **25575**.

`-S`, `--no-status`  
Disable Java Edition status.

`-s`, `--icon-size` `size`  
Server icon width as the number of terminal characters. The height will
be half of this width. The default value is **32**.

`-t`, `--timeout` `duration`  
Maximum time to wait for a response before timing out. The `duration` is
a sequence of decimal numbers, each with optional fraction and a unit
suffix. Valid unit suffixes include **ms**, **s**, and **m**. For
example, **1.5s**, **1500ms**, and **1s500ms** are equivalent. The
default value is **1s** (one second).

`--version`  
Print `minefetch` version.

`-x`, `--blocked`  
Check if the server is on Mojang’s blocklist.

## Print Output

This is the default mode. The server icon is printed if not disabled
with `-I` followed by information lines along its right edge.

Java Edition lines:

**MOTD**  
Message of the day. The text is trimmed and centered for visual parity,
however, some messages may appear differently aligned in Minecraft. Some
servers will fall back to legacy formatting for old protocol versions.

**Ping**  
Connection latency. Latencies less than 50 ms are colored green, between
50 and 100 yellow, and above 100 red.

**Version**  
Reported version. This is only visible in Minecraft when the
server-reported version is incompatible. Some servers always report an
incompatible version to display arbitrary information.

**Players**  
Online and maximum player counts along with a list of players, if given.
The player list is visible in Minecraft when hovering over the player
count. The online and maximum player counts may be arbitrarily set. Some
servers use the player list to display arbitrary information.

**Protocol**  
The server version name and Protocol Version Number (PVN). If the PVN is
not recognized, it will be printed alone. See
<span class="Sx">BUGS</span>.

**Icon**  
Server icon information. The icon is always a 64 × 64 PNG image. What
varies and is printed is whether it is interlaced, the bit depth, and
color type. As per the PNG standard, the bit depth is a power of two
from 1 to 16, and the color type is one of the following:

- grayscale

- grayscale + alpha

- indexed

- RGB

- RGBA

**Secure chat**  
Whether the server requires chat messages to be cryptographically
signed. This serves as a measure to verify the sender and prevent
tampering but also allows chat reporting.

**Prevents chat reports**  
Only printed if the server reports that it prevents Mojang’s chat
reporting.

**Mods**  
Forge mods. Only printed if the server is running Forge and reports one
or more mods.

**Query**  
Whether the Query protocol is enabled on the server. Only printed if
`-q` is passed but the Query protocol is disabled or no additional
information is returned.

**Software**  
Server software. Only printed if `-q` is passed and the reported value
is nonempty.

**Plugins**  
Server plugins. Only printed if `-q` is passed and at least one plugin
is reported.

**Crossplay**  
Whether a Bedrock Edition server is running on the same host.

**Host**  
User-provided domain name. Only printed if `host` is a domain name.

**SRV**  
Resolved SRV record host. Only printed if `host` is a domain name
associated with a Minecraft SRV record.

**IP**  
User-provided or resolved IP address.

**Port**  
User-provided or resolved port.

**Bedrock port**  
The Bedrock Edition server port for crossplay. Only printed if crossplay
is detected.

**Blocked**  
Whether the server is on Mojang’s blocklist. Only printed if `-x` is
passed.

**Cracked**  
Whether the server is running in offline mode. Only printed if `-c` is
passed.

**Whitelist**  
Whether the server is whitelisted. Only printed if `-c` is passed and
the server is running in offline mode.

**RCON**  
Whether the RCON protocol is enabled on the server. Only printed if `-r`
is passed.

Bedrock Edition lines:

**Java**  
Only printed if `-b` is not passed and no Java Edition is detected on
the host.

**Name**  
Like the Java Edition’s MOTD.

**Level**  
Not visible in Minecraft. May be empty.

**Ping**  
Same as for Java Edition.

**Version**  
Server version name and protocol number.

**Players**  
Online and maximum player counts.

**Edition**  
**MCPE** (Minecraft: Pocket Edition) or **MCEE** (Minecraft: Education
Edition).

**Game Mode**  
Game mode name and ID. Not used by Minecraft.

**Host**  
User-provided domain name.

**IP**  
User-provided or resolved IP address.

**Port**  
User-provided or default port.

A color palette is printed at the end of all information lines if not
disabled with `-P`. It consists of the 16 Minecraft legacy formatting
colors. Bedrock Edition’s additional 12 colors are printed when `-b` is
passed or the Java Edition server is offline. The colors may be
approximations without true color support.

## Raw Output

This mode prints the raw server response data. Data must be explicitly
asked for to be printed. Only Java Edition status is printed by default.
Only Bedrock Edition status is printed if `-b` is passed. Query protocol
status is printed only if `-q` is passed.

See <https://minecraft.wiki> for details on these formats.

# ENVIRONMENT

Various environment variables such as `TERM` and `COLORTERM` are used to
determine terminal color support.

The following informal standards for overriding color detection are
supported. In order of precedence:

`FORCE_COLOR`  
**0** for disabling color support, **1** for 16 colors, **2** for 256
colors, and **3** for true color support. See <https://force-color.org>.

`NO_COLOR`  
If set to a nonempty value, color support is disabled. See
<https://no-color.org>.

The `--color` flag will override any environment configuration.

# EXAMPLES

Local server status:

    $ minefetch

Remote server:

    $ minefetch hypixel.net

Explicit port:

    $ minefetch hypixel.net:25565

IPv4 address:

    $ minefetch 127.0.0.1

IPv6 address:

    $ minefetch ::1

IPv6 address and port:

    $ minefetch [::1]:25565

Using the 1.8.9 protocol.

    $ minefetch -p 1.8.9 hypixel.net

Bedrock Edition:

    $ minefetch -b play.lbsg.net

# SEE ALSO

<span class="Xr">neofetch(1)</span>

# AUTHORS

<span class="An">Bhavjit Chauhan</span> ⟨<minefetch@bhavjit.com>.⟩

# CAVEATS

As a measure against server scanners, some servers only respond to a
second status request. Servers can also disable status reporting
altogether, so not receiving a response does not necessarily mean the
server is offline.

Only the **MOTD** text accepts the modern text component format which
supports true color. Other formatted text uses legacy formatting codes
which only support 16 colors in Java Edition and 28 in Bedrock Edition.

Bedrock Edition servers do not have an associated icon. The default
image is printed for all Bedrock Edition servers.

# BUGS

Legacy servers (pre-1.7) are not supported.

Version names are generated at build time, so newer servers may have
their **Protocol** reported as the raw Protocol Version Number (PVN)
only and newer versions need to passed using their PVN for `-p`.
