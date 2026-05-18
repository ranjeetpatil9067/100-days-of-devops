# Day 01 - Create Temporary User with Expiry Date

## 📌 Task

As part of the temporary access `mark` requires access for a limited duration.

### Requirements:
- Create a user named `mark`
- Perform the task on **App Server 3**
- Set the account expiry date to `2027-03-28`
- Username must be lowercase

---

## ⚙️ Commands Used

### Step 1 — Connect to App Server 3

```bash
ssh user@app-server-3
```

### Step 2 — Create the User with Expiry Date

```bash
sudo useradd -e 2027-03-28 mark
```

---

## 🔍 Verification

Check if the user was created successfully:

```bash
id mark
```

Check expiry date:

```bash
sudo chage -l mark
```

Expected output should show:

```bash
Account expires : Mar 28, 2027
```

---

## 🧠 What I Learned

- How to create temporary Linux users
- How account expiry works in Linux
- Usage of the `-e` option with `useradd`
- How to verify user expiry using `chage`

---

## ⚠️ Errors Faced

- Need to ensure the username is in lowercase
- Date format must be `YYYY-MM-DD`

---

## ✅ Fix

Used proper Linux date format:

```bash
2027-03-28
```

and created the user in lowercase:

```bash
mark
```

