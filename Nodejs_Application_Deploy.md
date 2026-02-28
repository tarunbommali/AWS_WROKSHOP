# 🚀 Node.js Application Deployment on AWS EC2 (Ubuntu)

This guide explains how to:

* Launch an EC2 Ubuntu instance
* Install Node.js
* Configure SSH in WSL
* Deploy your project using `rsync`
* Run the app in production

---

# 📌 1️⃣ Launch EC2 Instance

### ✅ Create Instance

* AMI: **Ubuntu Server (Latest LTS)**
* Instance Type: `t2.micro` (Free Tier)
* Create / Select Key Pair → `mynodeapp.pem`
* Configure Security Group:

  * Allow **SSH (22)**
  * Allow **HTTP (80)**
  * Allow **Custom TCP (3000)** (if needed)

Click **Launch Instance**

---

# 📌 2️⃣ Connect to EC2

```bash
ssh -i mynodeapp.pem ubuntu@your-ec2-public-ip
```

---

# 📌 3️⃣ Setup Server (Inside EC2)

## Update System

```bash
sudo apt update && sudo apt upgrade -y
```

## Install Node.js (v20)

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
```

## Verify Installation

```bash
node -v
npm -v
```

---

# 💻 4️⃣ Setup SSH Key in WSL (Windows Users)

If your `.pem` file is inside Windows:

### Copy it to Linux filesystem

```bash
cp /mnt/c/Users/Tarun/.ssh/mynodeapp.pem /home/tarun/
```

### Set Correct Permissions

```bash
chmod 400 /home/tarun/mynodeapp.pem
```

⚠ Never use `.pem` from `/mnt/c` directly.
Linux permissions will not work properly.

---

# 📌 5️⃣ Install Required Tools in WSL

```bash
sudo apt update
sudo apt install rsync openssh-client -y
```

---

# 🚀 6️⃣ Deploy Application Using Rsync

From your project root directory (inside WSL):

```bash
rsync -avz \
--exclude node_modules \
--exclude .gitignore \
--exclude .env \
--exclude .idea \
--exclude access \
--exclude Procfile \
-e "ssh -i ~/aws123.pem" \
./ ubuntu@ec2-13-49-244-4.eu-north-1.compute.amazonaws.com:~/app
```

---

## 🔎 Explanation

| Option      | Meaning                   |
| ----------- | ------------------------- |
| `-a`        | Archive mode              |
| `-v`        | Verbose                   |
| `-z`        | Compression               |
| `--exclude` | Skip unnecessary files    |
| `-e`        | Specify SSH key           |
| `./`        | Current project directory |
| `~/app`     | Destination folder on EC2 |

---

# 📌 7️⃣ Run App on EC2

Login to EC2:

```bash
ssh -i ~/aws123.pem ubuntu@your-ec2-public-ip
```

Go to project directory:

```bash
cd ~/app
```

Install dependencies:

```bash
npm install
```

Start application:

```bash
npm start
```

---

# 🚀 Production Setup (Recommended)

Install PM2:

```bash
sudo npm install -g pm2
```

Start app:

```bash
pm2 start app.js
pm2 save
pm2 startup
```

---

# 🌐 Access Application

```
http://your-ec2-public-ip:3000
```

Make sure:

* Port 3000 is allowed in Security Group
* App listens on `0.0.0.0`, not `localhost`

Example:

```js
app.listen(3000, "0.0.0.0");
```

---

# ⚠ Important Notes

* Keep `.pem` file secure
* Never commit `.pem` to GitHub
* Never push `.env` to public repo
* Always exclude `node_modules` in rsync

---

# 🎯 Recommended Improvements

* Use Nginx as reverse proxy
* Use PM2 cluster mode
* Setup HTTPS with Let's Encrypt
* Setup CI/CD pipeline
* Use Docker for containerized deployment

---

