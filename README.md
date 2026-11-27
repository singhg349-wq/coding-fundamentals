# Coding Fundamentals — C Systems & Python Simulations

![tests](https://github.com/singhg349-wq/coding-fundamentals/actions/workflows/tests.yml/badge.svg)

Four foundational projects in **C** and **Python** focused on operating-system scheduling, memory-safe data structures, and discrete-event simulation. Every C program is verified leak-free under **Valgrind**, and every Python simulation includes an automated `unittest` suite using only the standard library.

## Projects at a Glance

| Project | Language | Core Concepts | Build & Verify |
|---|---|---|---|
| [**CPU Scheduler Simulator**](cpu-scheduler-simulator/) | C, Make, Valgrind | First-Come, First-Served (FCFS) and Round Robin (RR) scheduling, array-based ready queue, mid-quantum arrivals, tick timeline, turnaround/response time, context switches | `cd cpu-scheduler-simulator && make && make valgrind` |
| [**Hash Table & Postal Code Lookup**](hash-table-postal-lookup/) | C, Make, Valgrind | Open-addressing hash table with linear probing, tombstone deletion, integer load-factor resizing (`2/3` threshold), generic `void *` API, city-to-postal-code CLI | `cd hash-table-postal-lookup && make && make testing` |
| [**Bank Teller Queue Simulator**](bank-teller-queue-simulator/) | Python (`unittest`) | Multi-server single-queue (FIFO) discrete-time simulation, custom command-language tokenizer, partial-cycle service and cumulative idle-time accounting | `cd bank-teller-queue-simulator && python3 -m unittest -v` |
| [**War Card Game Simulator**](war-card-game-simulator/) | Python (`unittest`) | Object-oriented game engine (`Card`, `Deck`, `Pile`), total-ordering operator overloading, recursive tie (`war`) resolution, 52-card conservation tests across seeded runs | `cd war-card-game-simulator && python3 -m unittest -v` |

---

## 1. C Systems & Data Structures

### [CPU Scheduler Simulator](cpu-scheduler-simulator/)

Simulates how a single CPU executes a workload of processes (`pid arrival_time cpu_burst_time`) under **FCFS** and **Round Robin** with a configurable time quantum.

```sh
cd cpu-scheduler-simulator
make CC=gcc
./sched --policy=RR --quantum=2 --in="Workload Samples/workload1.txt"
```

```text
time: 0 1 2 3 4 5 6 7 8 9 10 11
run : 0 0 1 1 0 0 2 1 1 0 0 0
P0: first run=0 completion=12 TAT=12 RESP=0
P1: first run=2 completion=9 TAT=7 RESP=0
P2: first run=6 completion=7 TAT=3 RESP=2
System: ctx_switches=5, avgTAT=7.333, avgRESP=0.667
```

- **What it demonstrates:** Two-pass exact allocation for workload parsing, an $O(1)$ array-based ready queue, per-tick arrival checks inside the quantum loop so mid-slice arrivals enter the queue on time, and strict context-switch counting that excludes idle ticks.

---

### [Hash Table & Postal Code Lookup](hash-table-postal-lookup/)

A general-purpose open-addressing string-to-`void *` hash table (`ht.c` / `ht.h`) paired with a Canadian city-to-postal-code lookup tool (`pcode.c`) built strictly on the public interface.

```sh
cd hash-table-postal-lookup
make
make testing
printf 'Edmonton\nCalgary\n' | ./pcode cities.txt
```

```text
Edmonton
T5J1A1,T6G2R3,T5K0L4,T6E5L8
Calgary
T2P1J9,T3A0E2
```

- **What it demonstrates:** Contiguous linear probing, tombstone (`DELETED`) slots that preserve probe chains while allowing slot reuse, integer-only load-factor checks (`(used + 1) * 3 > capacity * 2`) triggered on occupied-plus-tombstone count so heavy churn rehashes cleanly, and three dedicated Valgrind-checked test binaries (`test_ht`, `test_resize`, `test_update`).

---

## 2. Python Discrete-Event & Object-Oriented Simulations

### [Bank Teller Queue Simulator](bank-teller-queue-simulator/)

Models a bank where multiple tellers pull customers from a single shared FIFO queue across discrete time cycles, driven by a small command language (`call`, `add`, `service`, `status`, `quit`).

```sh
cd bank-teller-queue-simulator
python3 banking.py example_commands.txt
python3 -m unittest -v
```

- **What it demonstrates:** Hand-written character-loop command tokenization, same-cycle customer pickup when a teller becomes free, partial-cycle idle accounting when a customer finishes mid-cycle, and invariant tests verifying `service_time + idle_time == elapsed_time` for every teller.

---

### [War Card Game Simulator](war-card-game-simulator/)

Models the card game War with `Card`, `Deck`, and `Pile` classes, deterministic `--seed` replays, and recursive war resolution when face-off cards tie.

```sh
cd war-card-game-simulator
python3 game_of_cards.py --seed 3
python3 -m unittest -v
```

- **What it demonstrates:** Full rich-comparison operator overloading (`__lt__`, `__le__`, `__gt__`, `__ge__`, `__eq__`, `__ne__`, `__hash__`) separating total suit-tiebroken ordering (`max()`, `sorted()`) from rank-only round comparisons (`Card.value()`), recursive pot accumulation on chained ties, and card-conservation tests verifying all 52 cards across thousands of seeded games.

---

## Continuous Integration

Every push and pull request runs [.github/workflows/tests.yml](.github/workflows/tests.yml) on Ubuntu:
1. **C Systems & Valgrind:** Compiles both C projects with `gcc` and runs all policies, sample workloads, unit test binaries, and CLI pipelines under `valgrind --error-exitcode=1 --leak-check=full`.
2. **Python Discrete-Event Simulations:** Runs the `unittest` suites for both Python projects across Python 3.10 and 3.12.

## License

All projects in this collection are licensed under the [MIT License](LICENSE).
