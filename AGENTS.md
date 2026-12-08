# MageSuite_RemotePortInOrder

## Overview

- Module: `MageSuite_RemotePortInOrder`
- Namespace: `MageSuite\RemotePortInOrder`
- Package: `creativestyle/magesuite-remote-port-in-order`
- GitLab repo: `magesuite/remote-port-in-order`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Sales`: the plugged `\Magento\Sales\Model\Order`

## Summary

Appends the client's TCP source port (`REMOTE_PORT`) to the IP address stored in an order's `remote_ip`, so `sales_order.remote_ip` holds `IP:port` instead of the bare IP. There is no configuration; the module is active as soon as it is enabled.

## Features

### 1. Remote port in order IP

- Why: not documented in code or git history; `README.md` links to a Confluence page. An IP plus source port is what is needed to identify a customer behind a shared (carrier-grade NAT) address
- Entry: `Plugin/Sales/Model/Order/AddRemotePortToIp.php`, `around` plugin on `\Magento\Sales\Model\Order::setRemoteIp()` (`etc/di.xml`, global, no sortOrder)
- DB: `sales_order.remote_ip` (varchar 45, core column)
- Logic:
  - port read from `RequestInterface::getServer('REMOTE_PORT')`; nothing is added without a port (CLI, cron, consumers) or for a `null` IP
  - skipped when the value already matches `/(\d[\d.]+):(\d+)\b/`, so an IPv4 `IP:port` is not extended twice
  - core calls `setRemoteIp()` when the quote is converted to an order (`sales_convert_quote` fieldset copy in `\Magento\Quote\Model\Quote\Address\ToOrder`), so the port is the one of the request placing the order; a REST order creation gets the API caller's port
- Gotchas:
  - behind a load balancer, Varnish or CDN, `REMOTE_PORT` is the port of the proxy connection, not of the customer; the core IP may already be the forwarded client IP, so IP and port can come from different hops
  - the "already has a port" regex also matches many IPv6 addresses (e.g. `2a02:8108:...` contains `02:8108`), so most IPv6 addresses get no port; IPv6 values that do get one are ambiguous to read
  - every consumer of `remote_ip` (exports, fraud checks, payment modules sending the customer IP) now receives `IP:port`

## Tests

- `Test/Unit/Plugin/Sales/Model/Order/AddRemotePortToIpTest.php`: port appended, no port available (runs on the integration object manager)
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-remote-port-in-order/Test/` (run as in `mgs-cli`)
- Not covered: IP that already contains a port, IPv6
