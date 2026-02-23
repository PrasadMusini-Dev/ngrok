# ngrok Setup Guide (Windows)

This guide walks you through setting up ngrok on Windows to expose your local development server to the internet.

---

## Step 1: Download ngrok

Download ngrok from the official website: [https://ngrok.com/download/windows?tab=download](https://ngrok.com/download/windows?tab=download)

Once downloaded, extract the `.zip` file to a folder of your choice.

---

## Step 2: Add ngrok to Environment Variables

To use `ngrok` from any terminal, add its location to your system PATH:

1. Copy the path to the folder containing `ngrok.exe`.
2. Press **Win + R**, type `sysdm.cpl`, and press **Enter**.
3. Go to the **Advanced** tab and click **Environment Variables**.
4. Under **System variables**, select **Path** and click **Edit**.
5. Click **New** and paste the ngrok folder path.
6. Click **OK** to save.

You can now run `ngrok` from any terminal window.

---

## Step 3: Sign In & Get Your Authtoken

1. Visit the ngrok dashboard: [https://dashboard.ngrok.com/get-started/](https://dashboard.ngrok.com/get-started/)
2. Create an account or log in.
3. Copy your **Authtoken** from the dashboard.

---

## Step 4: Configure Your Authtoken

Open **Command Prompt** or **PowerShell** and run:

```bash
ngrok config add-authtoken YOUR_AUTH_TOKEN
```

> Replace `YOUR_AUTH_TOKEN` with the token you copied in Step 3.

---

## Step 5: Start Your Local Server

Start your backend development server:

```bash
npm run dev
```

Make sure your server is running on **port 5000**.

---

## Step 6: Expose Your Local Server to the Internet

Open a **new terminal** and run:

```bash
ngrok http 5000
```

ngrok will generate a public URL like:

```
https://abcd-1234.ngrok-free.app
```

You can share this URL to access your local server from anywhere on the internet.
