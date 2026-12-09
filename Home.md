Welcome to the ContactManager_App wiki!
# Contact Manager - Project wiki

## 📌 About this project
I built a Contact Manager in Python. It stores names, phone numbers, and emails. You can add, search, delete, and sort contacts.

## 📂 What's in each file
- **hash_table.py** — Where contacts are stored. Uses Separate Chaining to handle collisions.
- **contact.py** — The Contact class with name, phone, and email.
- **contact_manager.py** — The main program logic.
- **sorting.py** — Two sorting algorithms: Bubble Sort and Merge Sort.
- **test_collision.py** — Tests that collisions work correctly.
- **test.py** — Compares how fast each sorting algorithm runs.


## ⚡️ How it works


### Hash Table
- Calculates a position for each contact using a hash function
- Average search time: **O(1)** — very fast
- Worst case: **O(n)** — if many items end up in the same bucket
- Uses Separate Chaining: each position is a small list, so nothing gets lost when collisions happen

### Sorting
- **Bubble Sort** — Simple to understand, but slow with lots of data → O(n²)
- **Merge Sort** — Faster for bigger lists → O(n log n)

## 💥 What are collisions?
Sometimes two different names calculate to the same position. That's a collision. My test sets capacity to just 1 — everything goes into the same bucket — and proves all items are still found correctly. Separate Chaining handles it perfectly.

## ✅ Why I chose what I did
- Separate Chaining: simple, reliable, nothing gets lost
- Bubble Sort: fast enough for about 100 contacts, easy to understand and explain


