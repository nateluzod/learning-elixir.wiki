# Erlang 

## History
* Concurrency
* Fault tolerance
* Distribution
* High availability

## Features
* Immutable state
* Functional
* Processes as basic abstraction (vs classes)
* Message-passing concurrency (actor model of concurrency) - `messages`
* Processes monitored with automatic restarts - `supervisors`
* Distributed
* 99.9999999999% uptime, one second of downtime every 32 years

## Implementation
* Language
* BEAM VM
* Tooling

```
Erlang Code -> Compiler / HiPE -> .beam Bytecode -> BEAM VM -> Native code
```

# Elixir

## Adds things missing in Erlang
* Metaprogramming, added via Macros
* Polymorphism, added via Protocols
* Friendlier syntax
* Better build tools: Mix and Hex