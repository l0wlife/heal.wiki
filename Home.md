Welcome to the heal wiki!<br>
1. _type `make config` to start configuration of signal_<br>
2. _type `make` to compile the module_<br>
3. _type `insmod heal.ko` to insert module_<br>
4. _type `rmmod heal` to remove module_<br>

### Usage
1. _send your signal to any pid using kill. `kill -*your signal* 0`_<br>
2. _enjoy your shell!_<br>

### explanation
_heal hooks a kill system call to spawn a shell with *id(0) when user send a signal to any pid._<br>
_see the function "heal_root()" to understand how these values are changed._<br>
_see the function "hacked_kill()" to understand the hook this module make._<br>
_see the init function do understand the hooking process._<br><br>

_Read [Diamorphine](https://github.com/m0nad/Diamorphine) to learn more about LKM hooking._<br>
_Read [LKM Hacking](http://www.ouah.org/LKM_HACKING.html) to learn more about LKM Hacking._<br><br>

<t>_end!_<br>
_greetz to lowlife @ all friends_
