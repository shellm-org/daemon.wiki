## Name
**daemon** - wrapper for daemon (see lib/core/daemon)

- [Usage](#usage)
- [Description](#description)
- [Options](#options)
- [Examples](#examples)

## Usage
- `shellm-daemon start|stop|kill DAEMONS`
- `shellm-daemon [un]register DAEMONS`
- `shellm-daemon startall|stopall|killall`
- `shellm-daemon alias NAME [COMMANDS...]`
- `shellm-daemon runalias NAME`

## Description
Start and stop daemons written with core/daemon/* libraries.

## Options
- *`start DAEMON [ARGS...]`*:
  Start a daemon.
- *`stop DAEMON`*:
  Stop a daemon (will wait for its current execution to finish).
- *`kill DAEMON [SIGNAL]`*:
  Immediatly terminate a daemon (will send a TERM signal by default).
  The SIGNAL argument will be fed to `kill`.
- *`register DAEMONS`*:
  Remember these daemons to work with `all` options.
- *`unregister DAEMONS`*:
  Forget these daemons. They wont work with `all` options anymore.
- *`startall [ARGS...]`*:
  Start all daemons, with optional ARGS.
- *`stopall Stop all daemons.`*:
  
- *`killall [SIGNAL]`*:
  Kill all daemons with SIGNAL (default to TERM).
- *`alias NAME [COMMANDS...]`*:
  If COMMANDS are given, define a new alias named after NAME.
  If no COMMANDS are given, print the contents of alias NAME.
- *`runalias NAME`*:
  Run the commands in alias defined by NAME.
- *`help, -h, --help`*:
  Prints this help and exit.

## Examples
- **dae start reencode
Start the daemon called reencode.
You can then stop it with `stop reencode` or kill it with `kill reencode`.**
- **dae alias D1 &#34;kill reencode&#34; &#34;start normalize&#34;
Define an alias called D1 which will kill reencode daemon
then start normalize daemon when called.**
- **dae runalias D1
Call the D1 alias and run its commands.**
