# Zephyr Telnet keepalive verification notes

## Local development runs

I ran Twister on December 15, 2026, using Zephyr's native TCP stack on `native_sim`, Ubuntu 24.04 under WSL2, the host toolchain and GCC 13.3.0. The development build used base `4dc6bbf9941` and revision `765d049b1ac`. The signed submission `119ecce29b5` had the same Git tree.

| Development run | Recorded result |
| --- | --- |
| New tests before the backend configured keepalive | 33 of 37 passed. Three accepted-socket option checks failed and the silent-loss test reached its deadline with the original session still allocated. |
| Backend configured keepalive | 37 of 37 passed across 6 configurations. |
| AddressSanitizer and UndefinedBehaviorSanitizer enabled together | 37 of 37 passed across the same 6 configurations. |

The earlier suite included separate IPv4, IPv6, loss and disabled configurations alongside the 2 existing scenarios. The [review discussion](https://github.com/zephyrproject-rtos/zephyr/pull/129588) explains the consolidation. The totals above apply only to the earlier suite.

## Running the merged tests

Use a configured Zephyr west workspace with the [merged revision](https://github.com/zephyrproject-rtos/zephyr/commit/1806ef86003089850b6e460fd17d7313c132cb5d) checked out. From the Zephyr repository root on a Linux host with the native simulator prerequisites installed, run

```sh
ZEPHYR_TOOLCHAIN_VARIANT=host west twister -p native_sim \
  -T tests/subsys/shell/shell_backend_telnet \
  -s shell.backend.telnet.keepalive -v
```

The [scenario](https://github.com/zephyrproject-rtos/zephyr/blob/1806ef86003089850b6e460fd17d7313c132cb5d/tests/subsys/shell/shell_backend_telnet/tests.yaml) uses IPv4 loopback. Inspect the Twister results for `test_keepalive_socket_options`, `test_keepalive_idle_reachable_stays_connected` and `test_keepalive_silent_loss_recovery`.

The loss test checks that the loopback drop counter increases. The counter does not identify individual packets. The test polls the session number every 50 ms with a 10-second deadline. It provides a functional check of recovery without a client close. Measuring probe timing would require additional instrumentation.

The [LPC54628 observations](https://github.com/zephyrproject-rtos/zephyr/issues/127242) belong to the reporter's original experiment. The local runs used neither a physical Ethernet link nor an offloaded socket provider.
