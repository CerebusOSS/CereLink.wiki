Welcome to the CereLink wiki!
Notes for Linux users:
1. We need Qt 4.6 and above because of QSharedMemory and QtConcurrentRun, older distros may not ship this version, (one may try some backport software channel, or just build newer libraries).
2. If you run prebuilt binaries, or if libraries are not in the ususal distro location you can use `export LD_LIBRARY_PATH=/path/to/.so/files/` beforehand. 
To test this method do this: ‘LD_LIBRARY_PATH=/path/to/new/qt/so/files  ldd /path/to/libcbsdkx64.so’ and it should show that those Qt libraries are resolved with the path you mentioned instead of system path in /usr/lib.
Remember that some applications such as MATLAB may change that variable, and also may be shipped with their own version of Qt shared libraries, so you should check their version to see if that is right.
3. Prior to 6.04 port numbers 1001 and 1002 are used, they may require root permission (since v6.04 they are changed to 51001 and 51002). Either run binaries as root, or`setcap 'cap_net_bind_service=+ep' /path/to/program` in which you should give the cap to MATLAB, or Python interpreter, or your application using the sdk (also not a good idea). You can also use iptables to route the ports.
    To work around root problem in v6.03, make sure sdk uses 51001 and 51002 and route ports:
     iptables -t nat -A PREROUTING -p udp --dport 51001 -j REDIRECT --to-port 1001
     iptables -t nat -A PREROUTING -p udp --dport 51002 -j REDIRECT --to-port 1002
    To delete above routing:
     iptables -t nat --line-numbers -n -L
     then
     iptables -t nat -D PREROUTING $num

4. The lock file for shared memory is cbSharedDataMutex.lock, that is how multiple processes may access the same data, the first access becomes master (with UDP connection), the rest become client. This is useful only if multiple processes want to connect to the same NSP, for example a Python, a MATLAB and a SDK based application. Each process may have up to 4 active connections as master by providing the instance number.
5.  There are 6 shared memory files use “ipcs -ma” shows memory segments, then one can use “ipcrm” to remove them. I am going to put specific names of those files here to explain in the wiki


Notes for OSX:
Please read this before using the SDK on OSX,
 otherwise cbmex/cbpy will warn and basically tell you what you are reading in this file :)
 you probably need to use 'sudo' for these commands

1-
# To increase the shared memory buffer (I may fix this requirement in the future):
sysctl -w kern.sysv.shmmax=16777216
sysctl -w kern.sysv.shmall=4194304

2-
# to increase UDP memory buffer (default value on OSX is much lower than other OSes)
sysctl -w kern.ipc.maxsockbuf=8388608
# if the above complains, your RAM is low try the following:
# first see what the current value is:
sysctl kern.ipc.maxsockbuf
# mine is 6291456, but if yours is lower than 4194304 try this:
sysctl -w kern.ipc.maxsockbuf=4194304
# if the above complains, your RAM is low try lower values (but it is not recommended)
#  remember the value you set.

# These sysctl commands can be put in /etc/sysctl.conf (create one if it does not exist)
# something like this:
kern.sysv.shmmax=16777216
kern.sysv.shmall=4194304
kern.ipc.maxsockbuf=6291456

# if the value is anything but 8388608, when openning the library provide it like this:
cbmex('open', 'receive-buffer-size', value_above)

3-
Since 6.03 uses low port numbers we have to run MATLAB as root, or allow low port numbers,
 sorry but this is fixed in 6.04 onwards.
