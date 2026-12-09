# Object-oriented design (OOD) exercises

The primer includes six OOD solutions (Python, also as notebooks). The README
marks this section as **under development**, and the code is sketch-quality with
several bugs. Use the structure and ideas, and fix the issues listed below when
reproducing code.

## Approach for any OOD question

1. **Clarify** the requirements and scope: actors, core use cases, constraints, what is out of scope.
2. **Identify entities** (nouns become classes) and **behaviors** (verbs become methods). Identify relationships: inheritance (is-a), composition (has-a), association.
3. **Pick patterns deliberately**: enums for fixed sets (rank, state, suit, size), abstract base classes where subclasses differ in behavior, a manager/service class that owns collections and orchestrates (CallCenter, ParkingLot, UserService).
4. **Sketch the class skeleton**, then **walk through the key flows** (take a call, park a vehicle, deal a card) to validate it.
5. **Discuss extensions and edge cases**: concurrency, failure, capacity, invalid input.
6. Ask how much code is expected; do not over-implement.

## The six exercises

### Hash map
Separate chaining: `HashTable(size)` holds `table = [[] for _ in range(size)]` of `Item(key, value)`. Hash function: `key % size` (integer keys). `set` updates an existing key or appends; `get` and `remove` scan the bucket and raise `KeyError('Key not found')`. Discuss: collision handling (chaining vs open addressing), resizing and load factor, a hash function for non-integer keys.

### LRU cache
`Cache(MAX_SIZE)` = a `lookup` dict (key to node) + a `LinkedList` with `move_to_front`, `append_to_front`, `remove_from_tail`. `get` returns `node.results` and moves the node to the front. `set` updates and moves to front, or (if full) evicts the tail from both the list and the dict, then adds at the front. All operations O(1). This is the same structure used in the query-cache system design case.

### Call center
Three employee levels (`Rank`: OPERATOR, SUPERVISOR, DIRECTOR) as subclasses of an abstract `Employee` (`take_call`, `complete_call`, abstract `escalate_call`). `Call` has a `CallState` (READY, IN_PROGRESS, COMPLETE), a `rank` and an `employee`. `CallCenter` holds employee lists and a `deque` of queued calls. `dispatch_call` tries operators first, escalates to supervisors then directors, and queues the call if everyone is busy. Escalation: operator to supervisor to director; a director cannot escalate (raise). Open points: assigning a queued call when an employee frees up (`dispatch_queued_call_to_newly_freed_employee`), notifications.

### Deck of cards
`Suit` enum; abstract `Card` with `value` property and `is_available`; `BlackJackCard` (ace is 1 or 11, face cards 10); `Hand` with `score()`; `BlackJackHand` picks the best score at or under 21 else the smallest over, from `possible_scores()` (which accounts for aces); `Deck` with `deal_index`, `remaining_cards`, `deal_card`, `shuffle`. Good for discussing generic vs game-specific card classes.

### Parking lot
`VehicleSize` enum (MOTORCYCLE, COMPACT, LARGE); abstract `Vehicle` with `can_fit_in_spot`; `Motorcycle`, `Car`, `Bus` (a bus needs 5 large spots in a row). `ParkingLot` has `Level`s; each `Level` has `ParkingSpot`s (row, number, size) and `park_vehicle` / `_find_available_spot` / `_park_starting_at_spot` (multi-spot vehicles occupy consecutive spots). Discuss: spot assignment strategy, pricing, concurrency on spot allocation.

### Chat server
`UserService` (add/remove users, friend requests: add, approve, reject); `User` (friends, private chats keyed by friend id, group chats keyed by id, sent and received friend requests); abstract `Chat` with `PrivateChat` (two users) and `GroupChat` (add/remove user); `Message`; `AddRequest` with `RequestStatus` (UNREAD, READ, ACCEPTED, REJECTED). The model is the data layer; for a full chat system, combine with the system design framework (connections, delivery, presence, storage).

## Known issues in the primer's code (do not copy verbatim)

- **call_center.py**: `Employee.__init__` takes `call_center`, but the subclasses call `super(Operator, self).__init__(employee_id, name, Rank.X)` without it; `Supervisor` and `Director` call `super(Operator, self)` instead of their own class; `escalate_call` sets `self.call.level` while the `Call` class uses `rank`.
- **deck_of_cards.py**: uses `sys.MAXSIZE` (the attribute is `sys.maxsize`); `BlackJackHand.score` is also easy to get wrong because `possible_scores` is a stub.
- **parking_lot.py**: `Vehicle.__init__` has a bare `self.spot_size` expression (should assign `self.spot_size = spot_size`); `Car` and `Bus` check `spot.size`, but `ParkingSpot` defines `spot_size` and `vehicle_size`; `ParkingSpot.remove_vehicle` takes no vehicle argument but `Vehicle.clear_spots` passes one.
- **lru_cache.py**: `Node.__init__` sets `self.next = next` (the builtin); nodes have no `query`, but eviction reads `self.linked_list.tail.query`; `LinkedList` methods are stubs.
- **online_chat.py**: `PrivateChat.__init__` calls `super().__init__()` without the required `chat_id`.
- **Python 2/3 style**: `super(Class, self)` and explicit `object` bases are legacy; modern code would use `super().__init__(...)`.

When producing OOD answers for a user, write corrected, runnable code unless they ask for a sketch.
