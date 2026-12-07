# Auto Clicker

A simple Python-based Auto Clicker application that automatically clicks the mouse at a fixed position.

## Features

- Start automatic clicking by pressing the **E** key.
- Stop automatic clicking by pressing the **X** key.
- Automatically detects and saves the current mouse position.
- Performs mouse clicks at 0.1-second intervals.
- Uses multithreading to run the clicking process.

## Technologies Used

- Python
- PyAutoGUI
- Keyboard
- Threading

## Requirements

Install the required Python libraries:

```bash
pip install pyautogui keyboard
```

## Usage

1. Clone the repository:

```bash
git clone https://github.com/ssumoss/auto_clicker.git
```

2. Navigate to the project directory:

```bash
cd auto_clicker
```

3. Run the application:

```bash
python auto_clicker.py
```

4. Move your mouse to the desired position.
5. Press **E** to start automatic clicking.
6. Press **X** to stop clicking and exit the application.

## How It Works

The application captures the current mouse position when the E key is pressed. It then uses PyAutoGUI to perform automatic mouse clicks at that fixed position every 0.1 seconds.
