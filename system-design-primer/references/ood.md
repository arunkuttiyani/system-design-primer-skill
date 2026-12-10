# Object-oriented design (OOD) exercises

Last reviewed: December 2026.

Open this when the user wants OOD, low-level design (LLD) or machine-coding practice.

## Decision table

| Need | Default | Cost | Otherwise |
|---|---|---|---|
| Unknown format | Ask: sketch, key methods or running program? Language? | A minute | Invitation already says |
| Reuse, variation | Composition; enum or field for value differences | Wiring | Inheritance if subtypes honor the whole base contract |
| Swappable behavior | Pass in a function or `Protocol` object | Indirection | One rule: write it inline |
| Patterns (Strategy, State, Observer, Factory) | Only for a real second variant | Hidden control flow, more types | Direct call, `match` |
| Single instance | Create once, pass in | Longer constructors | Singleton rarely: hidden global state leaks between tests |
| Shared mutable state | One lock around each invariant | Serializes callers; deadlock if you call out while holding it | Contention: per-key locks (need lock order). Single owner: event loop or queue |
| Time, randomness, I/O | Inject clock, RNG, repository | More parameters | Pure logic needs none |

## How rounds are run (2025-2026)

From prep sites, not company rubrics; confirm with the recruiter.

- **Discussion:** one guide budgets about 35 minutes: requirements 5, entities 3, class design 10-15, implementation 10, extensions 5. Key methods in pseudocode often suffice.
- **Machine coding:** longer, often reported as 90-120 minutes; the program must run, pass test cases and absorb a change request.
- **Concurrency:** not universal; more common for senior roles, as a follow-up ("two cars, one spot") or the core prompt.
- **AI-enabled coding:** some companies (Meta, for example) use a multi-file codebase with an AI assistant. Not an LLD round, but it rewards reading class boundaries and verifying changes.

## Approach

1. **Requirements:** actors, 3-5 operations, rules, error cases, thread safety, out of scope.
2. **Entities:** nouns with state or invariants become classes. Give each piece of state one owner.
3. **Interfaces:** signatures, return types and exceptions before bodies.
4. **Implement** the main flow, then edge cases; trace a scenario or run asserts.
5. **Extend:** say which class changes. If "all of them", refactor first.

**Thread safety:** single `dict` and `list` operations will not corrupt the container, but check-then-act and read-modify-write are not atomic. Do not rely on the GIL. A `threading.Lock` covers one process; across servers use a database constraint, transaction or distributed coordination.

**Testability:** return values instead of printing, raise specific errors, leave state unchanged on failure.

## The six primer exercises

All nine samples ran with their asserts on Python 3.12.3 and 3.13 (not type-checked). Only those holding a lock are thread-safe.

### 1. Hash map

Separate chaining, load factor 0.75. Average O(1), worst O(n).

```python
from collections.abc import Iterator, MutableMapping

class HashMap[K, V](MutableMapping[K, V]):
    """Separate chaining; MutableMapping supplies get, in, update, ==."""

    def __init__(self, capacity: int = 8) -> None:
        if capacity < 1:
            raise ValueError("capacity must be positive")
        self._buckets: list[list[tuple[K, V]]] = [[] for _ in range(capacity)]
        self._size = 0

    def _bucket(self, key: K) -> list[tuple[K, V]]:
        return self._buckets[hash(key) % len(self._buckets)]

    def __getitem__(self, key: K) -> V:
        for k, v in self._bucket(key):
            if k == key:
                return v
        raise KeyError(key)

    def __setitem__(self, key: K, value: V) -> None:
        bucket = self._bucket(key)
        for i, (k, _) in enumerate(bucket):
            if k == key:
                bucket[i] = (key, value)
                return
        bucket.append((key, value))
        self._size += 1
        if self._size > 0.75 * len(self._buckets):
            self._resize(2 * len(self._buckets))

    def __delitem__(self, key: K) -> None:
        bucket = self._bucket(key)
        for i, (k, _) in enumerate(bucket):
            if k == key:
                del bucket[i]
                self._size -= 1
                return
        raise KeyError(key)

    def __iter__(self) -> Iterator[K]:
        for bucket in self._buckets:
            for k, _ in bucket:
                yield k

    def __len__(self) -> int:
        return self._size

    def _resize(self, capacity: int) -> None:
        items = [pair for bucket in self._buckets for pair in bucket]
        self._buckets = [[] for _ in range(capacity)]
        for k, v in items:
            self._bucket(k).append((k, v))

m: HashMap[str, int] = HashMap(2)
m.update({"a": 1, "b": 2, "c": 3})
m["a"] = 10
del m["b"]
assert dict(m) == {"a": 10, "c": 3} and m.get("b") is None
```

Costs: resize latency spikes (alternative: incremental rehash); poor locality (alternative: open addressing, which needs delete tombstones). Keys must not mutate while stored.

### 2. LRU cache

Dict plus doubly linked list, O(1). A miss returns `None`.

```python
from threading import Lock

class _Node[K, V]:
    __slots__ = ("key", "value", "prev", "next")

    def __init__(self, key: K, value: V) -> None:
        self.key, self.value = key, value
        self.prev: _Node[K, V] = self
        self.next: _Node[K, V] = self

class LRUCache[K, V]:
    def __init__(self, capacity: int) -> None:
        if capacity < 1:
            raise ValueError("capacity must be positive")
        self._capacity = capacity
        self._nodes: dict[K, _Node[K, V]] = {}
        # Circular sentinel: head.next is newest, head.prev is oldest.
        self._head: _Node = _Node(None, None)
        self._lock = Lock()

    def get(self, key: K) -> V | None:
        with self._lock:  # a read reorders the list, so it is a write
            if (node := self._nodes.get(key)) is None:
                return None
            self._unlink(node)
            self._push_front(node)
            return node.value

    def put(self, key: K, value: V) -> None:
        with self._lock:
            if (node := self._nodes.get(key)) is not None:
                node.value = value
                self._unlink(node)
            else:
                if len(self._nodes) == self._capacity:
                    oldest = self._head.prev
                    self._unlink(oldest)
                    del self._nodes[oldest.key]
                node = self._nodes[key] = _Node(key, value)
            self._push_front(node)

    def _unlink(self, node: _Node[K, V]) -> None:
        node.prev.next, node.next.prev = node.next, node.prev

    def _push_front(self, node: _Node[K, V]) -> None:
        node.prev, node.next = self._head, self._head.next
        self._head.next.prev = node
        self._head.next = node

c: LRUCache[str, int] = LRUCache(2)
c.put("a", 1)
c.put("b", 2)
assert c.get("a") == 1
c.put("c", 3)  # evicts b, the least recently used
assert c.get("b") is None and c.get("a") == 1 and c.get("c") == 3
```

Costs: one global lock (alternative: shards, each with its own LRU order); a one-off scan evicts hot keys (alternative: LFU or segmented LRU). In production, `functools.lru_cache` or `OrderedDict` is shorter. Follow-up: TTL.

### 3. Call center

Lowest eligible free rank takes the call, else it queues. A freed employee pulls the oldest eligible call (open in the primer).

```python
from collections import deque
from dataclasses import dataclass
from enum import IntEnum
from threading import Lock

class Rank(IntEnum):
    OPERATOR = 1
    SUPERVISOR = 2
    DIRECTOR = 3

@dataclass(eq=False)
class Call:
    id: str
    min_rank: Rank = Rank.OPERATOR

@dataclass(eq=False)
class Employee:  # rank is data, not a subclass: behavior does not differ
    name: str
    rank: Rank
    call: Call | None = None

class CallCenter:
    def __init__(self, employees: list[Employee]) -> None:
        self._staff = sorted(employees, key=lambda e: e.rank)
        self._waiting: deque[Call] = deque()
        self._lock = Lock()

    def dispatch(self, call: Call) -> Employee | None:
        with self._lock:
            return self._assign(call)

    def complete(self, employee: Employee) -> None:
        with self._lock:
            self._require_busy(employee)
            employee.call = None
            self._take_waiting(employee)

    def escalate(self, employee: Employee) -> Employee | None:
        with self._lock:
            call = self._require_busy(employee)
            if employee.rank is Rank.DIRECTOR:
                raise ValueError("a director cannot escalate")
            call.min_rank = Rank(employee.rank + 1)
            employee.call = None
            handler = self._assign(call)
            self._take_waiting(employee)
            return handler

    def _assign(self, call: Call) -> Employee | None:
        for e in self._staff:  # lowest eligible free rank first
            if e.call is None and e.rank >= call.min_rank:
                e.call = call
                return e
        self._waiting.append(call)
        return None

    def _take_waiting(self, employee: Employee) -> None:
        for call in self._waiting:  # oldest call this rank may handle
            if employee.rank >= call.min_rank:
                self._waiting.remove(call)  # safe: we return at once
                employee.call = call
                return

    def _require_busy(self, employee: Employee) -> Call:
        if employee.call is None:
            raise ValueError(f"{employee.name} has no call")
        return employee.call

op = Employee("op", Rank.OPERATOR)
boss = Employee("boss", Rank.DIRECTOR)
center = CallCenter([boss, op])
first, second, third = Call("1"), Call("2"), Call("3")
assert center.dispatch(first) is op and center.dispatch(second) is boss
assert center.dispatch(third) is None  # queued
assert center.escalate(op) is None  # first now waits for a higher rank
assert op.call is third  # freed operator takes the queued call
center.complete(boss)
assert boss.call is first
```

Costs: linear scans (alternative: queues per rank); an escalated call joins the back of the queue (alternative: priority queue).

### 4. Deck of cards

Generic card and deck; blackjack scoring composed on top.

```python
import random
from dataclasses import dataclass, field
from enum import StrEnum

class Suit(StrEnum):
    CLUBS = "C"
    DIAMONDS = "D"
    HEARTS = "H"
    SPADES = "S"

@dataclass(frozen=True, slots=True)
class Card:
    rank: int  # 1 = ace, 11..13 = jack, queen, king
    suit: Suit

    def __post_init__(self) -> None:
        if not 1 <= self.rank <= 13:
            raise ValueError("rank must be 1..13")

class Deck:
    def __init__(self, rng: random.Random | None = None) -> None:
        self._cards = [Card(r, s) for s in Suit for r in range(1, 14)]
        self._rng = rng or random.SystemRandom()

    def shuffle(self) -> None:  # shuffles the undealt cards
        self._rng.shuffle(self._cards)

    def deal(self) -> Card:
        if not self._cards:
            raise IndexError("deck is empty")
        return self._cards.pop()

    def __len__(self) -> int:
        return len(self._cards)

@dataclass
class BlackjackHand:  # game rules live here, so Card stays reusable
    cards: list[Card] = field(default_factory=list)

    def score(self) -> int:
        total = sum(min(c.rank, 10) for c in self.cards)
        # At most one ace can count as 11 without busting.
        soft = any(c.rank == 1 for c in self.cards) and total <= 11
        return total + 10 if soft else total

    def is_bust(self) -> bool:
        return self.score() > 21

def hand(*ranks: int) -> int:
    return BlackjackHand([Card(r, Suit.SPADES) for r in ranks]).score()

assert (hand(1, 13), hand(1, 1, 9), hand(1, 6, 10)) == (21, 21, 17)
deck = Deck(random.Random(7))  # seeded: repeatable tests
deck.shuffle()
assert len({deck.deal() for _ in range(52)}) == 52 and len(deck) == 0
```

Costs: another game needs its own hand class (extract a scoring `Protocol` then, not before).

### 5. Parking lot

Motorcycles fit any spot, cars compact or large, buses need five consecutive large spots in one row.

```python
from collections.abc import Sequence
from dataclasses import dataclass
from enum import IntEnum
from threading import Lock

class Size(IntEnum):
    MOTORCYCLE = 1
    COMPACT = 2
    LARGE = 3

@dataclass(frozen=True)
class Vehicle:
    plate: str
    size: Size  # smallest spot size that fits
    spots_needed: int = 1

def motorcycle(plate: str) -> Vehicle: return Vehicle(plate, Size.MOTORCYCLE)
def car(plate: str) -> Vehicle: return Vehicle(plate, Size.COMPACT)
def bus(plate: str) -> Vehicle: return Vehicle(plate, Size.LARGE, 5)

type SpotId = tuple[int, int, int]  # level, row, number

class ParkingLot:
    def __init__(self, levels: Sequence[Sequence[Sequence[Size]]]) -> None:
        self._rows = {(lv, r): tuple(row)
                      for lv, level in enumerate(levels)
                      for r, row in enumerate(level)}
        self._taken: set[SpotId] = set()
        self._parked: dict[str, list[SpotId]] = {}
        self._lock = Lock()

    def park(self, v: Vehicle) -> list[SpotId] | None:
        with self._lock:  # find and claim must be one atomic step
            if v.plate in self._parked:
                raise ValueError("already parked")
            if (spots := self._find(v)) is None:
                return None
            self._taken.update(spots)
            self._parked[v.plate] = spots
            return list(spots)

    def leave(self, plate: str) -> None:
        with self._lock:
            self._taken.difference_update(self._parked.pop(plate))

    def _find(self, v: Vehicle) -> list[SpotId] | None:
        for (level, r), row in self._rows.items():
            run: list[SpotId] = []  # consecutive usable spots
            for n, size in enumerate(row):
                if size >= v.size and (level, r, n) not in self._taken:
                    run.append((level, r, n))
                    if len(run) == v.spots_needed:
                        return run
                else:
                    run.clear()
        return None

lot = ParkingLot([[[Size.MOTORCYCLE, Size.COMPACT] + [Size.LARGE] * 5]])
assert lot.park(car("C1")) == [(0, 0, 1)]
assert lot.park(bus("B1")) == [(0, 0, n) for n in range(2, 7)]
assert lot.park(car("C2")) is None
assert lot.park(motorcycle("M1")) == [(0, 0, 0)]
lot.leave("B1")
assert lot.park(car("C2")) == [(0, 0, 2)]
```

Costs: first-fit is O(spots) and lets small vehicles break up bus-sized runs (alternative: best-fit over free sets per size). Follow-ups: fees; gates on separate servers need atomic allocation in the database.

### 6. Chat server

One `Chat` type covers private and group chats. Only the recipient can answer a request; only members read or send.

```python
from dataclasses import dataclass, field
from enum import StrEnum
from itertools import count
from threading import RLock

class RequestStatus(StrEnum):
    PENDING = "pending"
    ACCEPTED = "accepted"
    REJECTED = "rejected"

@dataclass(frozen=True)
class Message:
    seq: int
    sender: str
    text: str

@dataclass
class Chat:  # private and group chats differ by data, not by class
    id: str
    members: set[str]
    is_group: bool = False
    messages: list[Message] = field(default_factory=list)

class ChatService:
    def __init__(self) -> None:
        self._friends: dict[str, set[str]] = {}
        self._requests: dict[tuple[str, str], RequestStatus] = {}
        self._chats: dict[str, Chat] = {}
        self._ids = count(1)
        self._lock = RLock()  # re-entrant: respond() calls _open()

    def add_user(self, user: str) -> None:
        with self._lock:
            self._friends.setdefault(user, set())

    def request_friend(self, sender: str, to: str) -> None:
        with self._lock:
            if sender == to or not {sender, to} <= self._friends.keys():
                raise ValueError("invalid users")
            if to in self._friends[sender]:
                raise ValueError("already friends")
            if self._requests.get((to, sender)) is RequestStatus.PENDING:
                raise ValueError("answer their pending request instead")
            self._requests[sender, to] = RequestStatus.PENDING

    def respond(self, user: str, sender: str, accept: bool) -> str | None:
        with self._lock:
            if self._requests.get((sender, user)) is not RequestStatus.PENDING:
                raise ValueError("no pending request")
            if not accept:
                self._requests[sender, user] = RequestStatus.REJECTED
                return None
            self._requests[sender, user] = RequestStatus.ACCEPTED
            self._friends[user].add(sender)
            self._friends[sender].add(user)
            return self._open({user, sender}, is_group=False).id

    def create_group(self, owner: str, others: set[str]) -> str:
        with self._lock:
            if not others <= self._friends[owner]:
                raise PermissionError("can only add friends")
            return self._open({owner, *others}, is_group=True).id

    def send(self, chat_id: str, sender: str, text: str) -> Message:
        with self._lock:  # seq order matches stored order
            chat = self._member_chat(chat_id, sender)
            msg = Message(len(chat.messages) + 1, sender, text)
            chat.messages.append(msg)
            return msg

    def history(self, chat_id: str, user: str, after: int = 0) -> list[Message]:
        with self._lock:
            return self._member_chat(chat_id, user).messages[after:]

    def _open(self, members: set[str], is_group: bool) -> Chat:
        chat = Chat(f"chat-{next(self._ids)}", members, is_group)
        self._chats[chat.id] = chat
        return chat

    def _member_chat(self, chat_id: str, user: str) -> Chat:
        chat = self._chats[chat_id]
        if user not in chat.members:
            raise PermissionError("not a member")
        return chat

s = ChatService()
for name in ("ann", "bob", "eve"):
    s.add_user(name)
s.request_friend("ann", "bob")
assert (dm := s.respond("bob", "ann", accept=True)) is not None
s.send(dm, "ann", "hi")
s.send(dm, "bob", "hello")
assert [m.text for m in s.history(dm, "ann", after=1)] == ["hello"]
try:
    s.send(dm, "eve", "let me in")
    raise AssertionError("expected PermissionError")
except PermissionError:
    pass
```

Costs: one lock and unbounded history (alternative: per-chat sequencing, paginated store). Delivery, presence and retries belong to system design.

## Three current exercises

### 7. Rate limiter

Token bucket per key: allows bursts up to `capacity`, refills continuously.

```python
import time
from collections.abc import Callable
from dataclasses import dataclass
from threading import Lock

type Clock = Callable[[], float]

@dataclass
class _Bucket:
    tokens: float
    updated: float

class TokenBucketLimiter:
    def __init__(self, capacity: float, per_second: float,
                 clock: Clock = time.monotonic) -> None:
        if capacity <= 0 or per_second <= 0:
            raise ValueError("capacity and rate must be positive")
        self._capacity, self._rate, self._clock = capacity, per_second, clock
        self._buckets: dict[str, _Bucket] = {}
        self._lock = Lock()

    def allow(self, key: str, cost: float = 1.0) -> bool:
        if cost <= 0:
            raise ValueError("cost must be positive")
        with self._lock:
            now = self._clock()  # read inside the lock: no time reversal
            b = self._buckets.setdefault(key, _Bucket(self._capacity, now))
            b.tokens = min(self._capacity,
                           b.tokens + (now - b.updated) * self._rate)
            b.updated = now
            if b.tokens < cost:
                return False
            b.tokens -= cost
            return True

now = 0.0
limiter = TokenBucketLimiter(capacity=2, per_second=1, clock=lambda: now)
assert [limiter.allow("u1") for _ in range(3)] == [True, True, False]
assert limiter.allow("u2")  # keys are independent
now = 1.0
assert limiter.allow("u1") and not limiter.allow("u1")
```

Costs: idle keys are never evicted (add a TTL); limits are per process (alternative: atomic update in a shared store). Other algorithms: fixed window (boundary bursts), sliding log (exact, more memory).

### 8. Elevator

LOOK scheduling: keep going while requests remain ahead, then reverse. Time advances by `step()`.

```python
from collections.abc import Sequence
from dataclasses import dataclass, field
from enum import IntEnum

class Direction(IntEnum):
    DOWN = -1
    IDLE = 0
    UP = 1

@dataclass(eq=False)
class Car:
    floor: int = 0
    direction: Direction = Direction.IDLE
    stops: set[int] = field(default_factory=set)

    def step(self) -> bool:
        """Advance one tick (LOOK order). True means doors open here."""
        if self.floor in self.stops:
            self.stops.remove(self.floor)
            return True
        if not self.stops:
            self.direction = Direction.IDLE
            return False
        above = any(s > self.floor for s in self.stops)
        below = any(s < self.floor for s in self.stops)
        if self.direction is Direction.IDLE:
            self.direction = Direction.UP if above else Direction.DOWN
        elif self.direction is Direction.UP and not above:
            self.direction = Direction.DOWN
        elif self.direction is Direction.DOWN and not below:
            self.direction = Direction.UP
        self.floor += self.direction
        return False

    def cost_to(self, floor: int) -> int:
        """Estimated floors travelled before reaching `floor`."""
        ahead = (floor - self.floor) * self.direction >= 0
        if not self.stops or ahead:
            return abs(floor - self.floor)
        furthest = max if self.direction is Direction.UP else min
        turn = furthest(self.stops | {self.floor})
        return abs(turn - self.floor) + abs(turn - floor)

class Controller:  # single-threaded tick loop owns all state: no locks
    def __init__(self, cars: Sequence[Car], floors: range) -> None:
        self.cars, self._floors = list(cars), floors

    def call(self, floor: int) -> Car:
        if floor not in self._floors:
            raise ValueError("no such floor")
        car = min(self.cars, key=lambda c: c.cost_to(floor))
        car.stops.add(floor)
        return car

def served(car: Car) -> list[int]:
    order: list[int] = []
    while car.stops:
        if car.step():
            order.append(car.floor)
    return order

assert served(Car(floor=3, direction=Direction.UP, stops={1, 5, 7})) == [5, 7, 1]
assert Car(7, Direction.UP, {1}).cost_to(5) == 2  # already turning down
low, high = Car(floor=0), Car(floor=9)
assert Controller([low, high], range(10)).call(7) is high
```

Costs: ignores hall-call direction, capacity and door timing; dispatch is greedy and never reassigns. Extend with directional stop sets. The single-threaded tick loop owns all state.

### 9. Vending machine

Invariant: a rejected purchase changes neither stock nor money.

```python
from collections import Counter
from dataclasses import dataclass

COINS = (5, 10, 25, 100)  # cents; integers, never floats for money

@dataclass
class Slot:
    name: str
    price: int
    quantity: int

class VendingError(Exception): pass

def make_change(amount: int, coins: Counter[int]) -> list[int] | None:
    """Fewest coins from limited stock. Greedy fails: 30 from 25,10,10,10."""
    best: dict[int, list[int]] = {0: []}
    for coin, stock in coins.items():
        for _ in range(stock):
            for total, used in list(best.items()):
                new = total + coin
                if new <= amount and (
                        new not in best or len(used) + 1 < len(best[new])):
                    best[new] = [*used, coin]
    return best.get(amount)

class VendingMachine:  # one physical user at a time: no lock, no State classes
    def __init__(self, slots: dict[str, Slot], bank: Counter[int]) -> None:
        self._slots, self._bank = slots, bank.copy()
        self._inserted: list[int] = []

    @property
    def credit(self) -> int:
        return sum(self._inserted)

    def insert(self, coin: int) -> None:
        if coin not in COINS:
            raise VendingError("coin rejected")
        self._inserted.append(coin)

    def cancel(self) -> list[int]:
        refund, self._inserted = self._inserted, []
        return refund

    def select(self, code: str) -> tuple[str, list[int]]:
        slot = self._slots.get(code)
        if slot is None or slot.quantity == 0:
            raise VendingError("unavailable")
        if self.credit < slot.price:
            raise VendingError("insufficient credit")
        available = self._bank + Counter(self._inserted)
        change = make_change(self.credit - slot.price, available)
        if change is None:
            raise VendingError("cannot make change")
        # Every check passed, so commit. Failures above changed nothing.
        self._bank = available - Counter(change)
        self._inserted = []
        slot.quantity -= 1
        return slot.name, change

vm = VendingMachine({"A1": Slot("cola", 70, 1)}, Counter({25: 1, 10: 3}))
vm.insert(100)
assert vm.select("A1") == ("cola", [10, 10, 10]) and vm.credit == 0
vm.insert(100)
try:
    vm.select("A1")
    raise AssertionError("expected VendingError")
except VendingError:
    assert vm.cancel() == [100]
```

Costs: change search grows with coins times amount; assumes dispensing succeeds. Add a State pattern only if payment or dispensing becomes asynchronous.

## Known issues in the primer's code (do not copy verbatim)

The primer marks this section **under development**.

- **call_center.py**: `Employee.__init__` takes `call_center`, but the subclasses call `super(Operator, self).__init__(employee_id, name, Rank.X)` without it; `Supervisor` and `Director` call `super(Operator, self)` instead of their own class; `escalate_call` sets `self.call.level` while `Call` uses `rank`.
- **deck_of_cards.py**: uses `sys.MAXSIZE` (the attribute is `sys.maxsize`); `BlackJackHand.score` depends on `possible_scores`, which is a stub.
- **parking_lot.py**: `Vehicle.__init__` has a bare `self.spot_size` expression (should be `self.spot_size = spot_size`); `Car` and `Bus` check `spot.size`, but `ParkingSpot` defines `spot_size` and `vehicle_size`; `ParkingSpot.remove_vehicle` takes no vehicle argument but `Vehicle.clear_spots` passes one.
- **lru_cache.py**: `Node.__init__` sets `self.next = next` (the builtin); nodes have no `query`, but eviction reads `self.linked_list.tail.query`; `LinkedList` methods are stubs.
- **online_chat.py**: `PrivateChat.__init__` calls `super().__init__()` without the required `chat_id`.
- **Legacy style**: `super(Class, self)` and explicit `object` bases; use `super().__init__(...)`.

Give users runnable code in their language unless they ask for a sketch.

## Changed since the 2017 primer

- Typed Python 3.12+ replaces Python 2 idioms.
- Plain data and composition replace the `Employee`, `Card`, `Vehicle` and `Chat` subclass trees.
- Concurrency and testability are designed in; rate limiter, elevator and vending machine added.
- Prep guidance now covers runnable machine-coding and AI-enabled coding rounds.
- Free-threaded CPython is officially supported (optional), weakening "the GIL makes it safe" further.

## Interview one-liners

- "This differs only in data, so it is a field, not a subclass."
- "I'll add the interface when there is a second implementation."
- "One vehicle per spot, so find and claim share a lock."
- "A process lock does not help across servers; the database must enforce it."

## Volatile facts (verify before quoting)

| Fact | As of | Source |
|---|---|---|
| Suggested LLD timing: about 35 minutes in five phases | December 2026, prep guide | https://www.hellointerview.com/learn/low-level-design/in-a-hurry/delivery |
| Flipkart machine coding: 120 minutes, 90 of them coding (second-hand) | August 2026, prep site | https://prachub.com/resources/machine-coding-round-guide-2026-requirements-architecture-tests-and-working-code |
| Meta AI-enabled coding round: 60 minutes, rollout began October 2025 | December 2026, prep site | https://www.hellointerview.com/blog/meta-ai-enabled-coding |
| Free-threaded CPython supported but not the default build | Python 3.14 | https://peps.python.org/pep-0779/ |

## Sources

- https://www.hellointerview.com/learn/low-level-design/in-a-hurry/delivery
- https://www.hellointerview.com/learn/low-level-design/in-a-hurry/introduction
- https://www.hellointerview.com/learn/low-level-design/concurrency/intro
- https://www.hellointerview.com/blog/meta-ai-enabled-coding
- https://prachub.com/resources/machine-coding-round-guide-2026-requirements-architecture-tests-and-working-code
- https://docs.python.org/3/library/threadsafety.html
- https://peps.python.org/pep-0779/
