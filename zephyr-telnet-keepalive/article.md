# When a Quiet Connection Isn’t a Dead One: A Design Decision in Zephyr RTOS

*Recovering access to Zephyr's single-client Telnet shell while preserving a reachable user's idle session.*

By Nir Rozen

One of the details I found particularly interesting in [Zephyr issue #127242](https://github.com/zephyrproject-rtos/zephyr/issues/127242) was the log level.

The reporter connected a host to an NXP LPC54628 board through an Ethernet switch, opened a Telnet session and disconnected the host's cable at the switch. The board remained connected. After reconnecting the host, the reporter could establish new TCP connections, but the shell closed them immediately.

With log forwarding to the Telnet session disabled, this was still happening at the last check, 12 minutes after the cable was pulled. With the default log level, the first 3 attempts failed. The board released the previous session 16 seconds after the first attempt and a subsequent connection succeeded.

Why would changing the amount of information written to a terminal make a difference to my ability to connect to it?

## What happens to the first connection?

Zephyr's Telnet shell backend serves one client at a time. The TCP stack can complete a handshake with a second client while the first one is connected. When `telnet_accept()` obtains the new socket, it checks whether the client slot is occupied. If it is, the backend closes the new socket.

I would expect exactly that behavior if I were using the shell and someone else tried to connect.

The difficulty is establishing what happened to the first client. The board still has an Ethernet link to the switch. It has received neither a FIN indicating that the peer has finished sending data nor a reset terminating the connection. As far as its TCP stack is concerned, the connection can remain in `ESTABLISHED`.

![The host cable is unplugged from the switch. The board retains its link and its TCP connection remains established.](figures/01-switch.svg)

*Figure 1. Pulling the cable at the host end leaves the board's own Ethernet link up.*

What about TCP retransmissions? Assume that all the data the board sent before the cable was pulled has been acknowledged. What would it retransmit?

This is where the log level becomes interesting. Rejecting a second client generates a log message. If that message is also written to the first client's socket, the board now has data to deliver on a connection that might otherwise remain quiet. A failed delivery can eventually expose the problem.

The reporter suggested this explanation and had no packet capture to confirm it. I would be reluctant to draw a conclusion about the 16 seconds from those observations. What I could establish from the implementation was that with `CONFIG_SHELL_TELNET_INIT_LOG_LEVEL_NONE=y`, one source of writes to the session disappears. A perfectly reasonable configuration for an interactive shell could leave it with nothing to send.

## How long should I be allowed to stop typing?

Suppose I run a command on the board and spend the next 10 minutes examining the output against the source code. How long should the shell wait before disconnecting me?

If the requirement is to limit how long someone can reserve an unused terminal, an inactivity timeout is quite reasonable. In this case I wanted to recover the shell when the previous client could no longer be reached. I could reduce an inactivity timeout from 10 minutes to 30 seconds and still have exactly the same difficulty distinguishing the two cases.

Allowing a new connection to replace the current one would make reconnection very convenient. It would also allow someone opening a second terminal to interrupt a working session. The arrival of a new client tells me very little about the condition of the existing one.

The original reporter, [@0x416C6578616E646572](https://github.com/0x416C6578616E646572), had already proposed TCP keepalive, included a patch in the issue and tested it on the board. I used that work as the starting point for [my contribution to Zephyr](https://github.com/zephyrproject-rtos/zephyr/pull/129588).

## Which part of the system should detect the failure?

Suppose I add a timer to the shell. When it expires, I still need to decide what to send to the client and what response to expect. If I require a reply from the Telnet application, I have introduced a requirement for the client as well. All I wanted to establish was whether the other end of the existing TCP connection could still respond.

TCP already maintains the state of that connection at both ends. It can elicit a reply and report a timeout through the same socket the shell is monitoring. The shell, on the other hand, knows something TCP has no reason to know. **This particular connection occupies the only client slot.**

That is where I would divide the responsibility. The shell decides whether to probe and how long it is prepared to wait. TCP performs the probes and reports failure. The shell can then release the slot through its existing connection cleanup.

## What TCP can establish

On an idle connection with all outstanding data acknowledged, Zephyr's [native TCP implementation](https://github.com/zephyrproject-rtos/zephyr/blob/1806ef86003089850b6e460fd17d7313c132cb5d/subsys/net/ip/tcp.c#L3334-L3361) sends a probe with a sequence number one less than the next sequence number the peer expects. A peer that still has the connection can respond with an acknowledgment. No one has to type a character and the Telnet application has no command to process.

<iframe src="figures/probe.html" title="How a TCP probe with SEQ 999 elicits ACK 1000 without sending a character" height="466" loading="lazy"></iframe>

*In [this example](figures/probe.html), the client expects byte 1000 before the probe arrives. It still expects byte 1000 after sending the acknowledgment.*

That last property is both useful and limiting. If I stop typing, my TCP stack can continue to respond. It can also continue to respond if my terminal application hangs. In both cases I can retain the only client slot.

Conversely, if my laptop is working and the network stops delivering packets in either direction, the board may eventually close my session. **TCP keepalive gives me evidence about the reachability of the TCP peer.** It cannot tell me whether the application is making progress or why the replies stopped arriving.

### Why configure the accepted socket?

Zephyr already had TCP keepalive support. Enabling `CONFIG_NET_TCP_KEEPALIVE` makes that facility available to the native stack. Each connection still needs to have keepalive enabled. The stack's default idle period alone was 7,200 seconds. That is a long time to wait for the first probe when one connection occupies the entire service.

The [merged change](https://github.com/zephyrproject-rtos/zephyr/pull/129588/files) leaves the Telnet option off by default. In a build already using the Telnet shell, the following settings enable it and show the default values for the 3 parameters.

```ini
CONFIG_NET_TCP_KEEPALIVE=y
CONFIG_SHELL_TELNET_KEEPALIVE=y
CONFIG_SHELL_TELNET_KEEPALIVE_IDLE=30
CONFIG_SHELL_TELNET_KEEPALIVE_INTVL=5
CONFIG_SHELL_TELNET_KEEPALIVE_CNT=3
```

The [backend](https://github.com/zephyrproject-rtos/zephyr/blob/1806ef86003089850b6e460fd17d7313c132cb5d/subsys/shell/backends/shell_telnet.c) owns the accepted socket. At that point in `telnet_accept()` I have the socket I need, know that the client can use the shell and can configure it before registering it with the socket service. I can use the same code for IPv4 and IPv6 and leave the defaults for every other application alone.

There is a small implementation detail I like here. The backend sets `TCP_KEEPIDLE`, `TCP_KEEPINTVL` and `TCP_KEEPCNT` before enabling `SO_KEEPALIVE`. On Zephyr's native stack the timer can then start once with the intended values. If a socket provider rejects an option, the backend logs a warning and continues serving the client. Recovery can take longer or fail to occur.

## When does the slot become available?

Consider a connection that becomes completely quiet after the last segment received from the client. Assume that the native stack accepted all the options and that none of the probes receives a reply.

![After 30 seconds an acknowledgment restarts the idle timer. Without a reply, TCP probes again at 35 and 40 seconds and times out at 45 seconds.](figures/02-probes.svg)

*Figure 2. Expected behavior with the Telnet defaults. Both users can be equally quiet at the keyboard.*

The third probe goes out at 40 seconds. TCP still has to allow time for the reply. At approximately 45 seconds, if all 3 probes have gone unanswered, the native stack closes the connection with `-ETIMEDOUT`.

<iframe src="figures/keepalive.html" title="Compare TCP keepalive probes on two quiet connections" height="445" loading="lazy"></iframe>

[Open the animation at full size](figures/keepalive.html). The animation compresses the initial 30 seconds more than the remaining 15. Packet travel and acknowledgment times are illustrative.

The socket service reports an error to `telnet_server_cb()`. The backend already knows how to end a client connection and release the slot. I did not need a second timer in the shell to decide when to do that.

The distinction between the last received segment and the physical failure matters when measuring recovery. In the reporter's experiment with the original patch, the board released the session **45 seconds after the last segment from the host**, approximately **30 seconds after the cable was pulled**. Both measurements describe the same event. The host was still unplugged when the slot became available.

One of the [review comments](https://github.com/zephyrproject-rtos/zephyr/pull/129588) concerned a configuration I had allowed even though I was using 3 probes by default. A count of 1 would make the loss of a single probe or its reply sufficient to disconnect the client. [RFC 9293, section 3.8.4](https://www.rfc-editor.org/rfc/rfc9293.html#section-3.8.4) explicitly addresses that possibility. The merged configuration accepts counts from 2 to 100.

I would choose the values with some knowledge of the network on which the device will operate. A shorter idle period increases probe traffic on quiet connections. Reducing the interval or the number of attempts gives a temporary interruption less time to clear. A combination that looks particularly good in a cable-pull experiment may be quite inconvenient on a network that occasionally loses connectivity for several seconds.

### What does an idle session cost?

I would compare RAM and firmware size in the target builds, particularly if the shell is the first use of keepalive. Enabling it in Zephyr's native stack adds [timer state to each TCP connection structure](https://github.com/zephyrproject-rtos/zephyr/blob/1806ef86003089850b6e460fd17d7313c132cb5d/subsys/net/ip/tcp_private.h#L301-L303). On battery power I would measure CPU and radio wakeups and their energy cost. With offloaded sockets I would check whether the provider supports the selected timers and can probe while the host sleeps. Across a fleet, even healthy idle sessions generate recurring traffic for as long as they remain open.

## Testing the session I wanted to keep

I was as interested in the client that should stay connected as I was in the one that should disappear. For both tests I wanted a period during which the shell received no input.

The [regression tests](https://github.com/zephyrproject-rtos/zephyr/blob/1806ef86003089850b6e460fd17d7313c132cb5d/tests/subsys/shell/shell_backend_telnet/src/main.c) use Zephyr's loopback interface on `native_sim`. I shortened the idle period to 3 seconds, the interval to 1 second and the count to 2. That gives a nominal detection time of 5 seconds.

| Test | What I checked |
| --- | --- |
| Socket configuration | Read back all 4 options on the server's accepted socket, identified by matching its peer address and port to the client's local endpoint. |
| Reachable idle client | Send `idle1`, wait 7 seconds, verify that the session number is unchanged and check that the backend receives `idle2` on the same connection. |
| Silent connection loss | Deliver `clientA`, drop 100% of loopback packets and wait for the backend to retire the session. Restore delivery and verify that the backend receives `clientB` from a new connection. |

![Client A delivers data. During packet loss the shell releases A's slot. After delivery resumes, B connects and delivers data before the test closes A.](figures/03-recovery.svg)

*Figure 3. Order of events in the silent-loss test. The shaded interval ends before client B attempts to connect.*

There are two details in the last test that I consider particularly important.

I leave client A's socket open until after client B has delivered its data. Closing A to simulate a failure could give the server exactly the notification missing in the original problem. I also check the change in session number while packets are still being dropped, before B attempts to connect. Otherwise, an implementation that simply let B displace A could appear to solve the problem.

Why check the data from B? A successful `connect()` followed by an immediate close was the behavior that led to the issue in the first place.

In my initial local run, with the tests in place and the backend still leaving keepalive disabled, A's session remained allocated through the 10-second test deadline. With the change in place, the reachable idle session survived and B delivered its data in the loss experiment. The deadline allows time for the test to observe recovery. It is not a measurement of recovery latency.

During review we consolidated the keepalive checks into [one IPv4 test configuration](https://github.com/zephyrproject-rtos/zephyr/blob/1806ef86003089850b6e460fd17d7313c132cb5d/tests/subsys/shell/shell_backend_telnet/tests.yaml). The loopback driver starts with packet delivery enabled, so the idle test can run in the same build as the packet-loss test. The test restores delivery after introducing the loss.

With keepalive configured, [all 37 tests passed across 6 configurations](evidence/) in my local run before we consolidated the suite. I did not verify the implementation locally on physical hardware or with offloaded socket providers.

## What would I measure?

If I were evaluating this change on a device, I would want to know how long it takes to regain a usable shell after losing the client. I would also want to know how often I lose a usable shell during network interruptions from which the original connection would otherwise have recovered.

I can improve the first measurement considerably by disconnecting the current user every time another client connects. I can even make a reconnection test pass that way.

That is why I would keep the 7-second wait in the regression suite. It exceeds the 5 seconds we configured for detecting an unresponsive peer. I can easily spend considerably longer than that reading the output of a single command.

The same distinction appears in distributed systems, remote management interfaces and long-lived service connections. Whenever a system must reclaim a limited resource after a failure, it must also decide what evidence is sufficient to justify taking that resource away from its current owner.

Silence alone is rarely enough.
