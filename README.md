# Convenient Shop Desktop Application

Convenient Shop is an early desktop application project built with Python and CustomTkinter for a small shop management use case.

The project was created as part of my learning process while practicing desktop UI design, multi-page application flow, and basic shop/customer interactions.

## Features

- Welcome screen
- User login and signup screens
- Customer dashboard
- Product category browsing
- Product image assets for common convenience-store items
- Basic shopping and checkout-style interface structure

## Tech Stack

- Python
- CustomTkinter
- Tkinter-style desktop UI structure
- Local image assets

## Repository Structure

```text
.
├── welcome.py
├── login.py
├── signup.py
├── user_dashboard.py
└── images/
```

## How to Run

Clone the repository:

```bash
git clone https://github.com/AbdulkareemAhed/convenientshop.git
cd convenientshop
```

Install the main UI dependency:

```bash
pip install customtkinter
```

Then try running the welcome screen:

```bash
python welcome.py
```

## Current Status

This is an early learning project and still needs cleanup before it can be considered a polished application.

Known cleanup items:

- Add or restore the missing database helper file used by the login/dashboard code
- Create a `requirements.txt` file
- Improve error handling
- Organize the code into clearer modules
- Add screenshots to this README
- Add better setup instructions after the database flow is cleaned up

## What I Learned

- Building a multi-screen desktop application in Python
- Structuring UI files across login, signup, welcome, and dashboard screens
- Working with local image assets
- Understanding why documentation and project organization matter

## Future Improvements

- Add a working local database layer
- Add admin/product management features
- Improve the checkout flow
- Add input validation
- Package the app for easier installation
