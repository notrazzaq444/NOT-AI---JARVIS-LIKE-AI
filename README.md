# NOT AI Assistant

### Your Personal AI Assistant. Built for Possibilities.

NOT is a personal AI assistant designed to provide an intelligent, convenient, and accessible desktop experience. It combines Python and Node.js to power its functionality.

Setting up NOT is simple. You don't need advanced programming knowledge. Just follow the instructions below.

---

# 🚀 1. Getting Started

Follow these steps to download and install NOT on your Windows PC or laptop.

## Step 1: Download NOT

First, download the NOT project from this GitHub repository.

1. Open the NOT GitHub repository.
2. Click the **Code** button.
3. Select **Download ZIP**.
4. Extract the downloaded ZIP file.
5. Open the extracted NOT project folder.

You are now ready to install the required software.

---

# 💻 2. Install Required Software

Before setting up NOT, make sure the following software is installed on your computer.

### Python 3.12.0

NOT requires Python **3.12.0**.

Download Python from the official website:

https://www.python.org/downloads/release/python-3120/

During installation, make sure to enable:

**Add Python to PATH**

To verify the installation, open your terminal and run:

```bash
python --version
```

Expected output:

```text
Python 3.12.0
```

### Node.js v26.5.0

NOT also uses Node.js **v26.5.0**.

Download Node.js from:

https://nodejs.org/

Install Node.js and make sure it is accessible through your terminal.

To verify the installation, run:

```bash
node --version
```

Expected output:

```text
v26.5.0
```

### Check npm

npm is included with the Node.js installation.

Check whether npm is working:

```bash
npm --version
```

If it displays a version number, npm is ready to use.

---

# ⚙️ 3. Automatic Setup

This is the easiest part!

NOT includes an automatic setup script that handles the required setup process.

### Follow these steps:

1. Open the extracted NOT project folder.
2. Open a terminal inside the project directory.
3. Run the following command:

```bash
python setup.py
```

The setup process will automatically begin.

It will configure the project and install the required components according to the setup script.

**Important:**

- Do not close the terminal while setup is running.
- Make sure your internet connection is working.
- Wait until the setup process finishes successfully.

You do not need to manually install every dependency.

---

# 🔑 4. API Configuration

NOT uses API configuration to connect with supported AI services.

An example configuration file is included in the project:

```text
api_keys.example.json
```

If the API configuration does not load automatically after setup, follow these instructions.

### Create Your API Configuration

1. Find `api_keys.example.json` inside the project folder.
2. Create a copy of this file.
3. Rename the copied file to:

```text
api_keys.json
```

4. Open `api_keys.json` using a text editor.
5. Enter your own API key in the appropriate field.
6. Save the file.

Make sure the filename is exactly `api_keys.json`, not `api_keys.json.txt`.

### Run Setup Again

If NOT still does not detect the configuration, run:

```bash
python setup.py
```

Wait for the setup process to finish.

Your API configuration should now be ready, provided the application supports the configured API fields.

### API Key Security

- Use your own API keys.
- Never share your private API keys publicly.
- Never upload your actual `api_keys.json` file to GitHub.
- Keep your personal credentials private.

---

# ▶️ 5. Launching NOT

Once everything is installed and configured, you are ready to launch NOT.

Open the NOT project directory in your terminal and run:

```bash
python main.py
```

NOT should now start!

That's it. Your personal AI assistant is ready to use.

---

# 🖥️ 6. Desktop Shortcut & Windows Customization

Want to launch NOT without manually opening the project folder every time?

You can configure Windows shortcuts and startup options.

Depending on your Windows configuration, you can customize:

### Desktop Shortcut
Create a desktop shortcut to launch NOT more conveniently.

### Shortcut Name
Change the displayed name of your shortcut to anything you like.

For example:

- NOT AI
- NOT Assistant
- My Personal AI

### Keyboard Shortcut
Assign a keyboard shortcut to launch NOT directly.

### Automatic Startup
Configure NOT to start automatically when Windows starts.

### Personalization
You can customize available shortcut properties, launch options, and other Windows settings.

**Note:** These are Windows configuration options. They may require a shortcut that points to the correct NOT launch command and project directory.

---

# 📋 7. System Requirements

Make sure your computer has the following software installed.

| Requirement | Version / Details |
|---|---|
| Operating System | Windows PC / Laptop |
| Python | 3.12.0 |
| Node.js | v26.5.0 |
| npm | Included with Node.js |
| Internet | Required for online AI services |
| API Configuration | Personal API key where required |
| Storage | Sufficient space for project files and dependencies |

---

# 🧰 8. Commands Reference

Here are the important commands you may need while using NOT.

| Command | Purpose |
|---|---|
| `python --version` | Check Python version |
| `node --version` | Check Node.js version |
| `npm --version` | Check npm version |
| `python setup.py` | Run automatic setup |
| `python main.py` | Launch NOT |

---

# 🔧 9. Troubleshooting

### Problem: Python is not recognized

**Solution:**

Make sure Python 3.12.0 is installed and added to your Windows PATH.

Restart your terminal and try again.

### Problem: Node.js is not recognized

**Solution:**

Make sure Node.js v26.5.0 is installed correctly.

Restart your terminal and run:

```bash
node --version
```

### Problem: npm is not recognized

**Solution:**

Recheck your Node.js installation and make sure npm is available through PATH.

### Problem: API configuration is not loading

**Solution:**

1. Copy `api_keys.example.json`.
2. Rename the copy to `api_keys.json`.
3. Enter your own API key.
4. Save the file.
5. Run `python setup.py` again.

### Problem: Setup is not working

**Solution:**

Check the following:

- Python version is 3.12.0.
- Node.js version is v26.5.0.
- npm is installed.
- Internet connection is working.
- You are running the command from the correct project directory.

Then try:

```bash
python setup.py
```

### Problem: NOT is not launching

**Solution:**

Make sure the setup process completed successfully and the API configuration is correct.

Then run:

```bash
python main.py
```

If the problem continues, check the error displayed in your terminal.

---

# ❓ 10. Frequently Asked Questions

**Q: Do I need programming knowledge to install NOT?**

No. The automatic setup script is designed to make installation easier.

**Q: Do I need both Python and Node.js?**

Yes. NOT requires Python 3.12.0 and Node.js v26.5.0.

**Q: Do I need my own API key?**

Where an AI service requires authentication, you need to configure your own API credentials.

**Q: Can I create a desktop shortcut?**

Yes. You can create a Windows desktop shortcut and configure its name and keyboard shortcut.

**Q: Can NOT start automatically with Windows?**

You can configure Windows startup using a suitable shortcut.

**Q: Do I need to run setup every time?**

No. Normally, setup is required for the initial installation. Run it again if configuration or dependencies need to be repaired.

---

# ❤️ 11. Final Words

NOT is designed to make AI assistance easier, more accessible, and convenient.

Getting started is simple:

1. Download NOT.
2. Install Python 3.12.0.
3. Install Node.js v26.5.0.
4. Run `python setup.py`.
5. Configure your API key if required.
6. Run `python main.py`.

**One project. Simple setup. Your personal AI assistant.**

---

### Project Information

**Project Name:** NOT AI Assistant

**GitHub Repository:** NOT-AI---JARVIS-LIKE-AI

**Technologies:** Python, Node.js

**Built with passion. Designed for possibilities.**

*Thank you for using NOT!* 🚀