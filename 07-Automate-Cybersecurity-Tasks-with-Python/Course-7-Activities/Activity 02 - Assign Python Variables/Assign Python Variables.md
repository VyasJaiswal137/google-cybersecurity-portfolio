# Activity 02: Assign Python Variables

## Objective
In this lab, I practiced creating, reassigning, and inspecting Python variables used to automate login-attempt monitoring for a restricted device—covering strings (`str`), lists (`list`), integers (`int`), and Booleans (`bool`), along with type inspection via `type()` and threshold comparisons using `<=`.

## Scenario
As a security analyst building a script to monitor login attempts on a restricted device, I defined variables to track the target device ID, the approved user allow list, the maximum permitted login attempts, the user's current attempt count, and whether the user is currently logged in.

---

## 1. Device ID String & Type Inspection (Tasks 1–2)
I assigned the restricted device's identifier (`"72e08x0"`) to `device_id` and verified its data type with `type()`:

```python
# Assign `device_id` to the restricted device identifier
device_id = "72e08x0"
print(device_id)

# Inspect the data type of `device_id`
device_id_type = type(device_id)
print(device_id_type)
```

**Output:**
```text
72e08x0
<class 'str'>
```

<p align="center">
  <img src="./Task_2.png" alt="Assigning device_id string and checking its data type in Jupyter Notebook" width="750">
</p>

Because the value is enclosed in quotes and contains both letters and digits, Python stores `device_id` as a string (`str`).

---

## 2. Approved Username Allow List & Reassignment (Tasks 3–5)
Next, I stored the approved usernames in a Python list (`username_list`) and verified its data type:

```python
# Assign the list of approved usernames
username_list = ["madebowa", "jnguyen", "tbecker", "nhersh", "redwards"]
print(username_list)

# Inspect the data type of `username_list`
username_list_type = type(username_list)
print(username_list_type)
```

**Output:**
```text
['madebowa', 'jnguyen', 'tbecker', 'nhersh', 'redwards']
<class 'list'>
```

<p align="center">
  <img src="./Task_4.png" alt="Checking the list data type of username_list" width="750">
</p>

When a new employee (`"lpope"`) was granted access to the device, I reassigned `username_list` to the updated allow list and printed the variable before and after to confirm the change:

```python
username_list = ["madebowa", "jnguyen", "tbecker", "nhersh", "redwards"]
print(username_list)

# Reassign `username_list` to include the newly authorized user
username_list = ["madebowa", "jnguyen", "tbecker", "nhersh", "redwards", "lpope"]
print(username_list)
```

**Output:**
```text
['madebowa', 'jnguyen', 'tbecker', 'nhersh', 'redwards']
['madebowa', 'jnguyen', 'tbecker', 'nhersh', 'redwards', 'lpope']
```

<p align="center">
  <img src="./Task_5.png" alt="Reassigning username_list to add lpope and displaying before and after output" width="750">
</p>

Reassigning the variable overwrote the previous list with the updated 6-user allow list.

---

## 3. Tracking Login Counts with Integers (Tasks 6–7)
To enforce a lockout policy, I created two integer variables: `max_logins` (maximum permitted attempts, set to `3`) and `login_attempts` (current attempts by a user, set to `2`), then confirmed both had type `int`:

```python
max_logins = 3
max_logins_type = type(max_logins)
print(max_logins_type)

login_attempts = 2
login_attempts_type = type(login_attempts)
print(login_attempts_type)
```

**Output:**
```text
<class 'int'>
<class 'int'>
```

<p align="center">
  <img src="./Task_7.png" alt="Assigning login_attempts integer and verifying int data type" width="750">
</p>

---

## 4. Boolean Threshold Comparisons & Login Status (Tasks 8–10)
I used the `<=` comparison operator to evaluate whether a user's login attempts remained within the allowed limit.

- **Within limit (`login_attempts = 2`, `max_logins = 3`):**
  ```python
  max_logins = 3
  login_attempts = 2
  print(login_attempts <= max_logins)
  ```
  **Output:** `True` — the user has not exceeded the maximum allowed attempts.

- **Exceeded limit (`login_attempts = 4`, `max_logins = 3`):**
  ```python
  max_logins = 3
  login_attempts = 4
  print(login_attempts <= max_logins)
  ```
  **Output:** `False` — the user has exceeded the threshold, which a security script can use to trigger an alert or account lockout.

<p align="center">
  <img src="./Task_9.png" alt="Evaluating login_attempts <= max_logins with 4 attempts returning False" width="750">
</p>

Finally, I assigned a Boolean flag (`False`, without quotes) to `login_status` to track whether a user is currently authenticated and verified its type:

```python
login_status = False
login_status_type = type(login_status)
print(login_status_type)
```

**Output:**
```text
<class 'bool'>
```

---

## Summary of Variables & Data Types

| Variable | Value Used | Python Data Type | Security Purpose |
| :--- | :--- | :--- | :--- |
| `device_id` | `"72e08x0"` | `str` | Identifies the target restricted device |
| `username_list` | `["madebowa", ..., "lpope"]` | `list` | Stores and updates the device's approved user allow list |
| `max_logins` | `3` | `int` | Defines the maximum failed/total login threshold |
| `login_attempts` | `2` → `4` | `int` | Tracks current login attempts against the threshold |
| `login_status` | `False` | `bool` | Flags whether a user session is currently authenticated |

## Takeaways
- **Matching data types to security logic:** Choosing the right type (`str` for IDs, `list` for allow lists, `int` for counters, `bool` for status flags) ensures comparisons and automation rules behave predictably.
- **Dynamic updates:** Variables can be reassigned as access policies or runtime counters change.
- **Boolean checks drive automation:** Expressions like `login_attempts <= max_logins` return `True` or `False`, forming the foundation for conditional alerts and access controls.