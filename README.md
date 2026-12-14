# UPVia

A terminal-based campus ride-hailing and grocery-errand app written in Python. Customers can request a ride between campus locations or send a grocery order (**Pabakal**), and riders can see live requests and accept them.

UPVia has no external dependencies. It uses only the Python standard library and stores everything in local JSON files.

## Features

- **Account system**: register and log in as a **Rider** or a **Customer**, with a password strength checker (weak, medium or strong) and a limit of 5 login attempts.
- **Passenger mode**: pick a pick-up and drop-off from grouped campus areas (CAS Area, SoTech Area, Main Road, Dorm Area).
- **Pabakal mode**: browse the grocery stock, add items by code, and get an itemized receipt. Stock levels are updated as you buy.
- **Rider interface**: a live-refreshing list of waiting requests. Accept one, then finish or cancel it.
- **Live status updates**: customers see when a rider accepts, cancels or completes their request. A customer can cancel a waiting request with `Ctrl + C`.
- **Persistent storage**: accounts, requests and stock are saved as JSON in `Database_Folder/`.

## Requirements

- Python **3.10 or newer** (the code uses `match` statements)

## Getting Started

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
python upvia_remaster.py
```

On first run, a `Database_Folder/` directory is created automatically.

### Set up the grocery stock

Pabakal mode reads `Database_Folder/grocery_stock.json`. Create it before using that mode. Each entry is `"CODE": [["Item name", price], stock]`:

```json
{
    "A1": [["Bottled Water", 20.0], 30],
    "A2": [["Instant Noodles", 15.5], 50],
    "A3": [["Bread Loaf", 55.0], 12]
}
```

Item codes are matched in title case, so `a1` is read as `A1`.

## How to Use

1. **Start the app**: `python upvia_remaster.py` opens the accounts menu:

   | Option | Action |
   |--------|--------|
   | 1 | Register Account |
   | 2 | Login Account |
   | 3 | View Accounts |
   | 4 | View Choices |
   | 5 | Enter UPVia (requires login) |

2. **Register and log in**, then choose option 5.
3. **As a Customer**, choose between:
   - **Passenger**: select a pick-up and drop-off area, then a place within it. The request is then posted and you wait for a rider.
   - **Pabakal**: enter item codes and quantities, type `done` to check out, and wait for a rider to accept.
4. **As a Rider**, you'll see a live list of waiting requests. Enter a number to accept one, then choose **Finish** or **Cancel**.

> **Tip:** To try the full flow on one machine, open two terminals in the project folder. Run one as a Rider and the other as a Customer.

## Project Structure

```
.
├── upvia_remaster.py     # Main app: menus, ride/order flows, JSON database handling
├── accounts_system.py    # Registration, login, password strength, role selection
├── pabakal_mode.py       # Grocery purchasing logic, stock table and receipt printing
├── terminal_commands.py  # Cross-platform screen clearing
└── Database_Folder/      # Created at runtime
    ├── accounts.json
    ├── requests.json
    └── grocery_stock.json
```

## Campus Locations

Locations are defined in the `AREAS` dictionary at the top of `upvia_remaster.py`. To add or rename places, edit that dictionary.

## Known Limitations

This is a learning project, and a few things are worth knowing before building on it:

- **Passwords are stored in plain text** in `accounts.json`. Do not reuse real passwords.
- The app uses **file polling** (JSON files checked every second), so it is meant for local demos rather than many concurrent users.
- There is no admin tool for editing stock. Edit `grocery_stock.json` by hand.

## Ideas for Future Improvements

- Hash passwords (for example with `hashlib` or `bcrypt`)
- Replace JSON files with SQLite
- Add ride history and rider/customer ratings
- Add a restocking option for Pabakal items

## License

Add a license of your choice (for example MIT) and note it here.
