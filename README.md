## obligatory personal dotfiles repository

_(plus some little shell scripts)_

### quick install

this archive is always up-to-date with git.

```sh
# with curl:
cd && curl -L https://github.com/notwa/rc/archive/master.tar.gz | tar zx && mv rc-master rc && rc/install
# with wget:
cd && wget -O - https://github.com/notwa/rc/archive/master.tar.gz | tar zx && mv rc-master rc && rc/install
```

### experimental install

this archive is only updated once a day.

```sh
# one time:
gpg --locate-key rc@glorp.wang
# many times:
cd && curl rc.glorp.wang | gpg --yes -o rc.tar -d - && tar xf rc.tar && rc/install
```

`curl` can be replaced by `wget -O-` or [`http`][httpie] or even [`burl`](#burl).
note that you can't pipe gpg directly into tar, because
because doing so would skip the signature being checked.

[httpie]: https://httpie.io/docs/cli

### shell compatibility

the following shells are taken into consideration, ordered from most to least compatible:

* zsh
* bash
* dash
* ash (busybox)

refer to the [compatibility table](#compatibility-table) for specifics.

**NOTE:** everything below this line is overwritten and automatically [regenerated.](/regenerate)

<!-- DOCUMENT -->

## shell functions

### [acquire](/sh/acquire#L255)

a file downloader and checksummer that ought to work anywhere.

### [argc](/sh/argc#L4)

validate the number of arguments in a function.

```sh
# usage: myfunc() { argc $# -(eq|le|ge) [0-9] "$0" || return; }

myfunc() {
    # use one of the following:
    argc $# -eq N "$0" || return
    argc $# -le N "$0" || return
    argc $# -ge N "$0" || return
    # where N is an integer between 0 and 9.
}
```

### [arith](/sh/arith#L7)

perform arithmetic using the shell and display the result.
see also [`hex`](#hex) and [`bin`](#bin).
this example requires zsh:

```
% db=6
% noglob arith 10**(db/20.)
1.9952623149688795
```

### [bak](/sh/bak#L4)

backup files by creating copies and appending ".bak" to their names.
this calls itself recursively to avoid clobbering existing backups.

```
$ touch -d '2001-12-25 16:30:00' butts
$ bak butts
$ touch butts
$ bak butts
$ ls -l
total 0
-rw-r--r-- 1 notwa None 0 Aug  1 08:02 butts
-rw-r--r-- 1 notwa None 0 Aug  1 08:02 butts.bak
-rw-r--r-- 1 notwa None 0 Dec 25  2001 butts.bak.bak
```

### [baknow](/sh/baknow#L9)

backup files by appending their timestamps given by [`now`.](#now)

```
$ touch -d '2001-12-25 16:30:00' butts
$ baknow butts
$ baknow butts
cp: overwrite 'butts.2001-12-26_01800000.bak'? n
$ ls -l
total 0
-rw-r--r-- 1 notwa None 0 Dec 25  2001 butts
-rw-r--r-- 1 notwa None 0 Dec 25  2001 butts.2001-12-26_01800000.bak
```

### [baks](/sh/baks#L10)

backup files by copying each and appending *the current* date-time,
irrespective of when the files were modified or created.

```
$ touch -d '2001-12-25 16:30:00' butts
$ baks butts
$ baks butts
$ ls -l
total 0
-rw-r--r-- 1 notwa None 0 Dec 25  2001 butts
-rw-r--r-- 1 notwa None 0 Dec 25  2001 butts.21-08-01_14-54-07.bak
-rw-r--r-- 1 notwa None 0 Dec 25  2001 butts.21-08-01_14-54-09.bak
```

### [bin](/sh/bin#L7)

perform arithmetic using the shell and display the result as
an unsigned 8-bit integer in binary.
see also [`arith`](#arith) and [`hex`](#hex).

```
$ bin 123
01111011
```

### [burl](/sh/burl#L4)

turn bash into a makeshift HTTP client.
inspired by [hackshell.](https://github.com/hackerschoice/hackshell/)
also works in most other shells thanks to netcat.

minimal/minified version: https://eaguru.guru/t/burl.sh (441 bytes)

```
$ burl httpbin.org/get

HTTP/1.1 200 OK
Date: Tue, 01 Jul 2024 00:00:00 GMT
Content-Type: application/json
Content-Length: 192
Connection: close
Server: gunicorn/19.9.0
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true

{
  "args": {},
  "headers": {
    "Host": "httpbin.org",
    "X-Amzn-Trace-Id": "Root=1-12345678-deadfadefeedfacebeefcafe"
  },
  "origin": "0.0.0.0",
  "url": "http://httpbin.org/get"
}
```

### [busiest](/sh/busiest#L4)

list directories in descending order by the number of files in them,
counted recursively.

```
$ cd && busiest | head -n3
144181 src
48840 work
21042 play
```

### [bylen](/sh/bylen#L72)

sort lines by length. several implementations are provided.

### [clash](/sh/clash#L4)

run a command through 10 different shells.

only returns false when no arguments are given.

### [compile](/sh/compile#L47)

this command is no longer relevant.
[please use zig instead.](https://ziglang.org/)
zig can cross-compile C code in a single command.
here's how to compile a program for a Raspberry Pi 2 Model B:

```sh
printf %s\\n '#include <stdio.h>' 'int main() { puts("yo waddup"); }' >hello.c
zig cc --target=arm-linux-gnueabihf -mcpu=cortex_a7 -o hello -Os -s -Wall hello.c
file hello
```

> hello: ELF 32-bit LSB executable, ARM, EABI5 version 1 (SYSV), dynamically linked,
> interpreter /lib/ld-linux-armhf.so.3, for GNU/Linux 2.0.0, stripped

### [confirm](/sh/confirm#L4)

display a simple yes-or-no prompt and return 0-or-1 respectively.

```
$ confirm && echo yay || echo nay
Continue? [y/N] y
yay
$ confirm && echo yay || echo nay
Continue? [y/N] n
nay
```

a real world example:

```
$ g1 && confirm && git commit -a --amend --no-edit
daf84e3 document a ton of stuff
Continue? [y/N] y
[master 92bdf76] document a ton of stuff
 Date: Sun Aug 1 09:27:25 2021 -0700
 20 files changed, 406 insertions(+), 29 deletions(-)
```

### [days](/sh/days#L4)

compute the number of days since a given date.

```
$ days 'January 1 1970'
18838
```

### [decently](/sh/decently#L4)

given a list of directories, update the last-modified timestamp
of each argument to that of the most recent file that it contains.

note that *files* are found recursively, but only the
*outermost directory* (the one specified by argument)
has its timestamp updated. symlinks are followed.
`.git` subdirectories are skipped over.
the timestamps of subdirectories are ignored.

### [dedupe](/sh/dedupe#L4)

copy a directory, but make hard/softlinks for identical files.

### [document](/sh/document#L147)

generate a markdown file out of docstrings in shell scripts.

**TODO:** describe. i have a rough outline written in my scrap file.

### [e](/sh/e#L9)

wrap around `$EDITOR` to run it as root if necessary.
this still needs some work to detect root-owned directories.

```
$ e /etc/sudoers
[sudo] password for notwa: 
```

**NOTE:** there also exists an e(1) program provided by
the *e-wrapper* package that i don't use.

### [ea](/sh/ea#L32)

**TODO:** document.

### [echo2](/sh/echo2#L4)

print arguments joined by spaces to stderr without parsing anything.

```
$ echo -e 'this\nthat' those
this
that those
$ echo2 -e 'this\nthat' those
-e this\nthat those
```

### [explore](/sh/explore#L4)

open a single directory in `explorer.exe`, defaulting to `$PWD`.

### [feud](/sh/feud#L4)

parse command-line arguments, mapping short-flags to variable names.

**NOTE:** the API is still experimental and will undergo major changes.

### [ff](/sh/ff#L4)

select a file from a given or current directory using
[`fzy`.](https://github.com/jhawthorn/fzy)

### [flaunt](/sh/flaunt#L97)

send diagnostic telemetry to a central server via [`notice`.](#notice)
currently, this is only used for reporting when servers come online.

### [ghmd](/sh/ghmd#L7)

convert a markdown file to HTML in the style of GitHub.
note that this uses GitHub's API, so it requires internet connectivity.

this script utilizes the CSS provided at
[sindresorhus/github-markdown-css.](https://github.com/sindresorhus/github-markdown-css)

```
~/sh/ghmd < ~/rc/README.md > ~/rc/README.html
```

### [grab](/sh/grab#L5)

download a file from my site and verify its integrity by its [minisign](https://github.com/jedisct1/minisign/) signature.

### [grop](/sh/grop#L10)

invoke grep with `-oP`.

**NOTE:** there also exists a grop(1) program provided by
the *grop* package that i don't use.

### [grop4](/sh/grop4#L4)

[`grop`](#grop) for IPv4s.

### [has](/sh/has#L4)

like `which`, but faster. results go in `$REPLY`, unset if none.

### [have](/sh/have#L9)

print the result of `which` if the program is found, else simply return 1.

```
export SOLVER="$(have kissat || have picosat || have cadical || have minisat)"
```

### [hex](/sh/hex#L7)

perform arithmetic using the shell and display the result as
an unsigned 32-bit integer in hexadecimal.
see also [`arith`](#arith) and [`bin`](#bin).

```
$ hex 0x221EA8-0x212020
0000FE88
```

**NOTE:** there also exists a hex(1) program provided by
the *basez* package that i don't use.

### [httpssl](/sh/httpssl#L9)

a very crude HTTPS/1.0 client using only OpenSSL.

affected by the `TIMEOUT` and `REDIRECTS` variables.
**NOTE:** you really don't want to run this directly.
this is used as a fallback in other scripts.

### [ify](/sh/ify#L4)

pipe one command through another, so you can still pass arguments to the former.

this is mainly useful for aliases. 99% of the time you'll use this with `less`.

```
$ alias ll="ify less ls -ACX --group-directories-first --color=force"
$ ll /etc
```

### [is_empty](/sh/is_empty#L4)

return 0 if the directory given by argument is empty.

### [isup](/sh/isup#L4)

return 0 if a given website returns a 2xx HTTP code.

```
$ isup google.com && echo yay || echo nay
yay
$ isup fdhafdslkjgfjs.com && echo yay || echo nay
nay
```

### [join2](/sh/join2#L4)

join every other line.

### [lsarchive](/sh/lsarchive#L4)

list the contents of an archive file in one of many formats.

borrowed from [prezto.](https://github.com/sorin-ionescu/prezto)

### [maybesudo](/sh/maybesudo#L4)

mimic certain features of `sudo` for systems without it installed.
as it stands, this mostly just handles some environment variables.

try this: `maybesudo -u "$USER" printenv`

### [minutemaid](/sh/minutemaid#L4)

check if the current minute is divisible by a given number,
and optionally execute a command if it is. if a command is given,
either execute the command and return its exit value,
or execute nothing and return 0. if a command is omitted,
either return 0 on the minute, or return 1.

note that a "minute" is relative to the seconds since the epoch,
not the minute of the hour. this ensures that commands will run
roughly every N minutes, regardless of the minute hand on the clock.

note that `minutemaid 1` will always return 0,
and `minutemaid 1 command` will always execute the command,
since every integral interval is evenly divisible by 1.
`minutemaid 0`, and any negative interval, is an error.

```
# crontab usage:
* * * * * minutemaid 9 ~/work/do_my_bidding # runs every nine minutes
# loop usage:
until minutemaid 9; do sleep 5; done
echo the wait is finally over; date
# improper usage:
while minutemaid 1; do sleep 1; done
echo this will never happen
```

### [mkdirt](/sh/mkdirt#L5)

**m**a**k**e a **dir**ectory for **t**emporary files, usually in memory.
building upon `mktemp -d`, `mkdirt` prefers to find common tmpfs mounts,
and avoids a couple inconsistencies in templates between Linux and BSDs.
it can be loaded as a library to set variables without echoing anything.

```
$ ~/sh/mkdirt
/dev/shm/tmp.BmDj9BrmTY
$ preload=:; . ~/sh/mkdirt
$ mkdirt this=that garbage=junk
$ printf '%s\n' "$this" "$garbage"
/dev/shm/that.Bp536YvkXi
/dev/shm/junk.0ymIZXsU8G
```

### [modpeek](/sh/modpeek#L4)

given module names, print which ones are loaded.
returns the number of modules that aren't loaded.

### [monitor](/sh/monitor#L4)

this is [watch(1)](https://www.man7.org/linux/man-pages/man1/watch.1.html)
loosely reimplemented as a shell script.

```
usage: monitor [-fs] [-n {period}] {command} [{args...}]
```

**NOTE:** there also exists monitor(1) programs provided by
the *389-ds-base* and *dmucs* packages that i don't use.

### [noccom](/sh/noccom#L6)

strip C-like comments; both multi-line and single-line.

### [note](/sh/note#L4)

act like [`echo2`,](#echo2) but use a bright color to stand out more.

**NOTE:** there also exists a [note(1)](https://www.daemon.de/projects/note/)
program provided by the *note* package that i don't use.

### [notice](/sh/notice#L321)

send messages or files to gotify and/or discord.

### [now](/sh/now#L4)

print a date-time (UTC) in a sortable format.
this takes a date or file as an argument,
else it defaults to the current time.
```
$ now
2019-05-27_35083906
$ now ~/sh/monitor
2017-03-14_82387259
$ now '@1234567890'
2009-02-13_84690000
```

### [pacbm](/sh/pacbm#L6)

display and order installed pacman packages by their filesize ascending,
and their sum. requires `expac`.

```
$ pacbm | head -n -1 | tail -2
  204.78M clang
  235.44M linux-firmware
```

### [pause](/sh/pause#L4)

pause — the companion script of [`confirm`.](#confirm)

```
$ pause
Press any key to continue
$ 
```

### [permit](/sh/permit#L13)

conditionally set executable permissions on each of its arguments.

flags:
* `-a` -- automatic: skip any files whose contents do not begin with
          with one of several signatures. this does not affect directories.
* `-m` -- manual: turn off automatic mode. (default)
* `-e` -- everything: consider both regular files and directories. (default)
* `-f` -- files: skip any arguments that are not regular files.
* `-d` -- directories: skip any arguments that are not directories.
* `-n` -- dry-run: don't actually change anything.
* `-v` -- verbose: print changes before making them.

the `-e`, `-f`, and `-d` flags all override one another, and any of them
can be combined with `-a`. arguments that are neither regular files nor
directories (such as symlinks) are always skipped. arguments that are
already executable by the current user are skipped. arguments that do
not appear to refer to an existing file are passed through to chmod.
directories are never recursed.

### [pre](/sh/pre#L4)

dump all the `#define`s that `$CC $CPPFLAGS $CFLAGS $LDFLAGS` would result in.

```
$ pre | grep char
#define __UINT_LEAST8_TYPE__ unsigned char
#define __UINT8_TYPE__ unsigned char
#define __INT8_TYPE__ signed char
#define __INT_LEAST8_TYPE__ signed char
#define __INT_FAST8_TYPE__ signed char
#define __UINT_FAST8_TYPE__ unsigned char
```

### [preload](/sh/preload#L7)

old dependency handler, deprecated by [`bootstrap`.](#bootstrap)

### [psbm](/sh/psbm#L4)

display and order processes by their memory usage ascending, and their sum.

```
$ psbm | head -n -1 | tail -2
  185.08M    1163 chromium
  199.95M    1060 chromium
```

### [rot13](/sh/rot13#L6)

rot13 with numbers rotated as well.

```
$ rot13 <<< abc123
nop678
```

**NOTE:** there also exists rot13(1) programs provided by
the *bsdgames* and *hxtools* packages that i don't use.

### [running](/sh/running#L6)

WIP

### [scount](/sh/scount#L9)

perform `sort | uniq -c | sort -n`, preferring GNU awk when available.

### [scramble](/sh/scramble#L6)

scrambles text in a predictable way using regex.

sacbremls ttex in a pdrceailtbe way unsig reegx.

**TODO:** consider renaming because scramble(1) already exists.

### [shcom](/sh/shcom#L4)

comment out text from stdin and wrap it in a markdown blockquote
for docstrings. this contains some extra logic for
handling already-commented and already-quoted text.
this allows `shcom` to be used with vim's visual selections
to update existing code examples.

as a simple example, `echo hey | shcom` produces, verbatim:

```
hey
```

### [shelly](/sh/shelly#L2)

(perl 5) invoke the first shell found from a list of shells
as an interactive, non-login shell. arguments are ignored.

### [similar](/sh/similar#L4)

highlight adjacent lines up to the first inequivalent character.

### [slit](/sh/slit#L13)

view specific columns of text.

### [slitt](/sh/slitt#L13)

view specific columns of text.
this version of `slit` uses tabs for its field separators.

### [sortip](/sh/sortip#L4)

sort lines numerically by IPv4 segments.

### [stfu](/sh/stfu#L46)

invoke a command, silencing stdout and stderr *unless* the command fails.

**NOTE:** don't use `stfu` for handling sensitive data or commands!
there is no guarantee that its output is unreadable to other users,
and in the absence of tmpfs mounts, it may write to a disk as well.

upon command failure, `stfu` exposes its own temporary path
as seen below, allowing the failing command to be inspected.

```
$ touch butts
$ STFU_TAIL=5
$ stfu 7z a butts.7z butts
$ stfu 7z a butts.7z asses
command failed with exit status 1:
7z a butts.7z asses

$ tail -n 5 -- /dev/shm/stfu.4VzxjXEiWs/out_1790826272
Scan WARNINGS for files and folders:

asses : errno=2 : No such file or directory
----------------
Scan WARNINGS: 1

$ tail -n 5 -- /dev/shm/stfu.4VzxjXEiWs/err_1790826272

WARNING: errno=2 : No such file or directory
asses

```

### [subdue](/sh/subdue#L9)

reconfigure your terminal's color scheme using a preset for [recolor.](#recolor)

![subdue colors](https://eaguru.guru/t/subdue.png)

### [sum](/sh/sum#L4)

compute the summation of its arguments without forking processes.
this relies on the shell's built-in arithmetic operators.

```
$ sum 1 2 3
6
```

**TODO:** consider renaming because sum(1) already exists.

### [trash](/sh/trash#L4)

output a given number of bytes from `/dev/random`.

```
$ trash 10 | xxp
3A A5 4F C7 6D 89 E7 D7 F7 0C
```

**TODO:** consider renaming because trash(1) already exists.

### [trunc](/sh/trunc#L4)

truncate text to fit within your terminal using the unicode character `…`.

```
$ echo $COLUMNS
84
$ seq 1 100 | tr '\n' ' ' | trunc
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31…
```

### [unarchive](/sh/unarchive#L4)

extract the contents of an archive file in one of many formats.

borrowed from [prezto.](https://github.com/sorin-ionescu/prezto)

### [ungit](/sh/ungit#L4)

remove the cruft from the diffs produced by git.

all arguments are passed to sed, so use `-i` for in-place editing.

### [unwrap](/sh/unwrap#L4)

join paragraphs into one line each.

### [v_lower](/sh/v_lower#L9)

transform the contents of a variable to lowercase.

### [v_upper](/sh/v_upper#L9)

transform the contents of a variable to uppercase.

### [wat](/sh/wat#L6)

wat — a better and recursive which/whence. for zsh only.

written by [leah2.](https://leahneukirchen.org/)

### [wipe](/sh/wipe#L4)

clear the screen and its scrollback, then print a high-contrast horizontal line.
using this, you'll know with absolute certainty that you're looking at the top of your history,
and that your terminal's scrollback didn't cap out and eat text.

**TODO:** rename because wipe(1) already exists.

### [witch](/sh/witch#L3)

this is a personal rewrite of `which` from Debian.
the original version didn't run on certain shells,
and inherited inconsistent behaviors from getopts.
the silent (`-s`) flag from Ubuntu has been added.

### [xxp](/sh/xxp#L4)

act like `xxd -p`, but nicely formatted.

**TODO:** support `-r` (reverse) argument.

```
$ xxd -p ~/rc/install | head -n2
23212f7573722f62696e2f656e762073680a232074686973207363726970
7420697320636f6d70617469626c65207769746820666f6c6c6f77696e67
$ xxp ~/rc/install | head -n2
23 21 2F 75 73 72 2F 62 69 6E 2F 65 6E 76 20 73
68 0A 23 20 74 68 69 73 20 73 63 72 69 70 74 20
```

### [ll (sh/zzz)](/sh/zzz#L32)

list files verbosely, fancily, ordered, but not recursively.

### [getit (sh/zzz)](/sh/zzz#L48)

invoke `git clone` with `--single-branch --depth 1`.

### [gd (sh/zzz)](/sh/zzz#L51)

invoke git's diff subcommand with fewer lines of context.

### [uno (sh/zzz)](/sh/zzz#L54)

invoke git's status subcommand, skipping untracked files.

### [gdp (sh/zzz)](/sh/zzz#L57)

invoke `gd` to diff a commit from its parent. the commit defaults to "HEAD".

### [glo (sh/zzz)](/sh/zzz#L63)

navigate git's commit tree succinctly.

### [rgn (sh/zzz)](/sh/zzz#L66)

invoke ripgrep without respecting `.gitignore` files.

### [curls (sh/zzz)](/sh/zzz#L75)

be a little smarter with curl. (HTTPS only)

### [revend (sh/zzz)](/sh/zzz#L87)

reverse the 4-byte endianness of a single file. *this is an in-place operation!*

### [clone (sh/zzz)](/sh/zzz#L90)

invoke rsync suitably for creating virtually indistinguishable copies of files.

**TODO:** rename because POSIX.1-2024 reserves this name.

### [aligntabs (sh/zzz)](/sh/zzz#L94)

align tab-delimited fields in stdin.

### [crawla (sh/zzz)](/sh/zzz#L105)

play Dungeon Crawl: Stone Soup through ssh on the akrasiac server.

### [crawlz (sh/zzz)](/sh/zzz#L108)

play Dungeon Crawl: Stone Soup through ssh on the develz server.

### [diff (sh/zzz)](/sh/zzz#L112)

use git's diff subcommand for general diffing.

### [gc (sh/zzz)](/sh/zzz#L117)

columnize text by using git's column subcommand.

**TODO:** consider renaming because gc(1) already exists.

### [counts (sh/zzz)](/sh/zzz#L121)

count files in the current directory, including files found recursively.

### [exts (sh/zzz)](/sh/zzz#L124)

count and sort file extensions in the current directory, including files found recursively.

### [nocom (sh/zzz)](/sh/zzz#L128)

strip single-line C-like and shell-like comments.

### [jrep (sh/zzz)](/sh/zzz#L131)

extract strings comprised of basic ASCII or Japanese codepoints.

### [bomb (sh/zzz)](/sh/zzz#L134)

add a Byte-Order Mark to a file.

### [cleanse (sh/zzz)](/sh/zzz#L137)

strip unprintable and non-ASCII characters.

### [double (sh/zzz)](/sh/zzz#L140)

print every line twice. <br/> print every line twice.

**NOTE:** there also exists a double(1) program provided by
the *plotutils* package that i don't use.

### [katagana (sh/zzz)](/sh/zzz#L145)

convert katakana codepoints to their equivalent hiragana.

this is occasionally useful when translating [debug text from ancient games.](https://tcrf.net/)

### [agga (sh/zzz)](/sh/zzz#L149)

run `apt-get` with settings to make it less obnoxious.

### [makepkgf (sh/zzz)](/sh/zzz#L153)

make the freakin' package!

### [rakef (sh/zzz)](/sh/zzz#L156)

make the freakin' gem!

### [relog (sh/zzz)](/sh/zzz#L159)

log on again to refresh your unix groups, etc.

### [shi7 (sh/zzz)](/sh/zzz#L162)

invoke `sha1sum` but only output the first 7 characters of each hash, a la git.

### [shit (sh/zzz)](/sh/zzz#L165)

`sh` it! receive files to `~/sh/` with `croc`.

### [carry (sh/zzz)](/sh/zzz#L168)

copy files in a plain way using rsync. affected by umask.

### [xxl (sh/zzz)](/sh/zzz#L171)

dump a file with `xxd` and view it in `less`. includes colors.

### [xxl1 (sh/zzz)](/sh/zzz#L174)

like `xxl`, but don't group bytes by two.

### [colors (sh/zzz)](/sh/zzz#L186)

display all combinations of foreground and background terminal colors.
this only includes the basic 16-color palette.

![terminal colors](https://eaguru.guru/t/terminal-colors-2024.png)

### [morecolors (sh/zzz)](/sh/zzz#L228)

print all 256 colors that are available on most terminals.

## miscellaneous

### [dummy (zshrc)](/home/zshrc#L83)

return 0, ignoring arguments.

### [OMFG (zshrc)](/home/zshrc#L218)

silence stdout.

### [STFU (zshrc)](/home/zshrc#L219)

silence stderr.

### [SWAP (zshrc)](/home/zshrc#L220)

swap stdout and stderr. uses fd 3 as an intermediary.

### [reload (zshrc)](/home/zshrc#L225)

reload zsh by wiping temp files, recompiling rc files,
and replacing the current process with a new zsh process.

### [dummy (bashrc)](/home/bashrc#L16)

return 0, ignoring arguments.

### [reload (bashrc)](/home/bashrc#L20)

reload the current shell -- runs initctl when passed arguments.

### [pl (shrc)](/home/shrc#L73)

print each argument on its own line.

### [refresh (shrc)](/home/shrc#L74)

invoke `hash -r`.

### [ADDPATH (shrc)](/home/shrc#L78)

append a directory to `$PATH` if it isn't already present.

### [PREPATH (shrc)](/home/shrc#L90)

prepend entries to `$PATH` and remove their duplications.

### [findsbin (shrc)](/home/shrc#L106)

automatically append sbin directories after bin directories.

## compatibility table

| script                                        | preference | ash | bash | dash | ksh | mksh | oksh | osh | posh | yash | zsh |
| --------------------------------------------- | ---------- | --- | ---- | ---- | --- | ---- | ---- | --- | ---- | ---- | --- |
| [acquire](#acquire)                           |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    |
| [aliases](#aliases)                           |  **false** | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    |
| [argc](#argc)                                 |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [arith](#arith)                               |        zsh | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [arrays](#arrays)                             |  **false** | ⭕    | ✔️    | ⭕    | ✔️    | ✔️    | ⭕    | ✔️    | ⭕    | ✔️    | ✔️    |
| [askey](#askey)                               |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [asn](#asn)                                   |       bash | ⭕    | ✔️    | ⭕    | ⭕    | ⭕    | ⭕    | ✔️    | ⭕    | ⭕    | ✔️    |
| [autosync](#autosync)                         |        zsh | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ✔️    |
| [bak](#bak)                                   |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [baknow](#baknow)                             |       *sh* | ⭕    | ✔️    | ✔️    | ⭕    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    |
| [baks](#baks)                                 |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [bin](#bin)                                   |        zsh | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [bootstrap](#bootstrap)                       |  **false** | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [burl](#burl)                                 |       bash | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [busiest](#busiest)                           |        zsh | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ✔️    |
| [bylen](#bylen)                               |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    |
| [checkweb](#checkweb)                         |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    |
| [clash](#clash)                               |       *sh* | ✔️    | ✔️    | ✔️    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ✔️    |
| [compile](#compile)                           |        zsh | ⭕    | ⭕    | ⭕    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ✔️    |
| [confirm](#confirm)                           |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [conflagrate-ash](#conflagrate-ash)           |  **false** | ✔️    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    |
| [conflagrate-bash](#conflagrate-bash)         |  **false** | ❔    | ✔️    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    |
| [conflagrate-net](#conflagrate-net)           |  **false** | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    |
| [conflagrate-oksh](#conflagrate-oksh)         |  **false** | ❔    | ❔    | ❔    | ❔    | ❔    | ✔️    | ❔    | ❔    | ❔    | ❔    |
| [conflagrate-zsh](#conflagrate-zsh)           |  **false** | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ✔️    |
| [countdiff](#countdiff)                       |       *sh* | ✔️    | ✔️    | ✔️    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ✔️    |
| [cutv](#cutv)                                 |        zsh | ⭕    | ⭕    | ⭕    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ✔️    |
| [dated](#dated)                               |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [days](#days)                                 |       *sh* | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [decently](#decently)                         |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [dedupe](#dedupe)                             |       *sh* | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [dfu](#dfu)                                   |       *sh* | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [diffit](#diffit)                             |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [document](#document)                         |       dash | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [e](#e)                                       |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [ea](#ea)                                     |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [echo2](#echo2)                               |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [explore](#explore)                           |       *sh* | ✔️    | ✔️    | ✔️    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ✔️    |
| [feud](#feud)                                 |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [ff](#ff)                                     |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [flaunt](#flaunt)                             |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [ghmd](#ghmd)                                 |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [glug](#glug)                                 |       dash | ✔️    | ✔️    | ✔️    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ✔️    | ✔️    |
| [grab](#grab)                                 |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [grop](#grop)                                 |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [grop4](#grop4)                               |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [has](#has)                                   |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [have](#have)                                 |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [hex](#hex)                                   |        zsh | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [httpssl](#httpssl)                           |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    |
| [ify](#ify)                                   |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [is_empty](#is_empty)                         |       bash | ⭕    | ✔️    | ⭕    | ✔️    | ⭕    | ⭕    | ✔️    | ⭕    | ⭕    | ✔️    |
| [isup](#isup)                                 |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [join2](#join2)                               |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [lepton](#lepton)                             |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [lsarchive](#lsarchive)                       |        zsh | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ✔️    |
| [maybesudo](#maybesudo)                       |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [minutemaid](#minutemaid)                     |       dash | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [mkdirt](#mkdirt)                             |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    |
| [modpeek](#modpeek)                           |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [monitor](#monitor)                           |        zsh | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ✔️    |
| [noccom](#noccom)                             |       *sh* | ✔️    | ✔️    | ✔️    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ✔️    |
| [note](#note)                                 |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [notice](#notice)                             |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [now](#now)                                   |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [obtain](#obtain)                             |       *sh* | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    |
| [optional](#optional)                         |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [pacbm](#pacbm)                               |       *sh* | ✔️    | ✔️    | ✔️    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ✔️    |
| [pause](#pause)                               |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ⭕    | ⭕    | ✔️    | ✔️    | ✔️    |
| [permit](#permit)                             |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [persist](#persist)                           |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    |
| [pre](#pre)                                   |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [preload](#preload)                           |  **false** | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [psbm](#psbm)                                 |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [rcdiff](#rcdiff)                             |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    |
| [recolor](#recolor)                           |       *sh* | ✔️    | ✔️    | ✔️    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ✔️    |
| [recombine](#recombine)                       |  **false** | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [rot13](#rot13)                               |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [running](#running)                           |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [scount](#scount)                             |       *sh* | ✔️    | ✔️    | ✔️    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ✔️    |
| [scramble](#scramble)                         |       *sh* | ✔️    | ✔️    | ✔️    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ✔️    |
| [scrute](#scrute)                             |  **false** | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [shcom](#shcom)                               |       *sh* | ✔️    | ✔️    | ✔️    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ✔️    |
| [shelly](#shelly)                             |   **perl** | *n/a*    | *n/a*    | *n/a*    | *n/a*    | *n/a*    | *n/a*    | *n/a*    | *n/a*    | *n/a*    | *n/a*    |
| [shorten_path](#shorten_path)                 |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [similar](#similar)                           |       *sh* | ✔️    | ✔️    | ✔️    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ✔️    |
| [slit](#slit)                                 |       dash | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [slitt](#slitt)                               |       dash | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [sortip](#sortip)                             |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [stfu](#stfu)                                 |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    |
| [subdue](#subdue)                             |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    |
| [sum](#sum)                                   |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [trash](#trash)                               |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [trunc](#trunc)                               |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [unarchive](#unarchive)                       |        zsh | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ✔️    |
| [ungit](#ungit)                               |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [unwrap](#unwrap)                             |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [v_domap](#v_domap)                           |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    |
| [v_lower](#v_lower)                           |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    |
| [v_upper](#v_upper)                           |       *sh* | ✔️    | ✔️    | ✔️    | ⭕    | ✔️    | ⭕    | ✔️    | ✔️    | ✔️    | ✔️    |
| [wat](#wat)                                   |        zsh | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ⭕    | ✔️    |
| [wipe](#wipe)                                 |       *sh* | ✔️    | ✔️    | ✔️    | ❔    | ❔    | ❔    | ❔    | ❔    | ❔    | ✔️    |
| [witch](#witch)                               |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [xxp](#xxp)                                   |       *sh* | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
| [zzz](#zzz)                                   |  **false** | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    | ✔️    |
